# talkmaster (Blood)

A [Blood](https://blood-lang.org/) re-implementation of
[talkmaster](https://github.com/rmoriz/talkmaster) 0.2.0 — a renderer for
[PODML](https://git.moriz.net/rmoriz/podml) episode documents. It turns an XML
episode description into audio files, speech, chapter marks, video frames and
advertising positions.

`talkmaster` is deliberately generic. It knows nothing about a particular show,
a particular voice vendor, or a particular feed. Everything it needs about the
episode — voices, text, timing, assets, credits — is in the PODML document and
its sibling assets. The renderer itself needs `ffmpeg` and `ffprobe` in `PATH`,
plus the credentials and the font listed under [Requirements](#requirements).

The implementation is written in Blood 0.0.23 (pre-alpha) and uses Blood's
`xml`, `regex`, `toml`, `http` and `image` packages. It is not a wrapper around
the original Rust binary.

## Status

Parity port of the Rust renderer: `check`, `bom`, and `render` (speech
synthesis, voice and duration guards, timeline resolution, ffmpeg mixing and
postproduction, generated covers, encoding, cues) are implemented. The test
suite covers parsing, validation, pronunciation/priming, providers, timeline
resolution, bill of materials, TrueType rasterisation, card rendering and mix
helpers.

Known gaps are listed at the bottom; they match the upstream project's gaps
plus the intentional implementation differences noted under
[Blood port notes](#blood-port-notes).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.23` (pinned in
  `package.blood`). Install:

  ```sh
  curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh
  sh install.sh --version 0.0.23
  export PATH="$HOME/.blood/bin:$PATH"
  ```

- `ffmpeg` and `ffprobe` in `PATH` (with `libx264` and `libmp3lame` for MP4/MP3
  outputs; `ebur128`, `alimiter`, `sidechaincompress`, `amix`, `acrossfade`
  filters).
- An API key for the speech provider you name: `OPENAI_API_KEY`,
  `GEMINI_API_KEY` or `GOOGLE_API_KEY`, `ELEVENLABS_API_KEY`, or
  `OPENROUTER_API_KEY`. Also one for a `src="auto"` cover when the speech path
  does not already use that provider. Not needed for `--tts silent`,
  `src="card"`, `check`, an `openai-compatible` server that takes no key, or the
  macOS-only `apple` provider.
- A system font for `src="card"` covers, or `TALKMASTER_CARD_FONT` pointing at
  a single `.ttf`.

## Build

```sh
blood check
blood test
blood build talkmaster.main -o talkmaster
./talkmaster --version
```

Every green CI run on `main` refreshes the rolling `latest` release with
prebuilt binaries for Linux x86-64, Linux arm64 and macOS arm64.

## Usage

```sh
# Parse and validate only; no network, no audio.
talkmaster check episode.xml

# Every asset with its credit, copyright, and source.
talkmaster bom episode.xml
talkmaster bom episode.xml --json --out bom.json

# Use named provider definitions from a specific file.
talkmaster check episode.xml --config studio.toml
talkmaster bom episode.xml --config studio.toml

# Render every output the document declares.
talkmaster render episode.xml

# Render with silence instead of speech (for layout tests).
talkmaster render episode.xml --tts silent

# Render with provider definitions from a specific file.
talkmaster render episode.xml --config studio.toml

# Ignore caches and redo everything.
talkmaster render episode.xml --force

# More requests in flight for a long document.
talkmaster render episode.xml --jobs 8

# Put outputs somewhere else.
talkmaster render episode.xml --out build/
```

`check` verifies the document against the schema-level structure and the
semantic rules (paths, references, priming, output compatibility). `render`
then synthesizes each speech unit, mixes the timeline, and encodes every
output.

### Verbosity

`-v` prints the stages on stderr, `-vv` and `-vvv` add more detail. The flag is
global, so `talkmaster -vv render episode.xml` and `talkmaster render -vv
episode.xml` are the same. Stdout keeps the result paths.

Exit code 1 means the document is invalid or rendering failed; the message
names the offending element or file.

### Example

`examples/hello/episode.xml` renders with the built-in silent provider and a
generated card cover, so it needs no API key:

```sh
./talkmaster render examples/hello/episode.xml --tts silent
```

## How it works

```
main.blood          CLI parsing, subcommands, stage orchestration
model.blood         flat-arena document model (episodes, nodes, tracks)
xmltree.blood       strict XML tree on the pkg/xml incremental scanner
parse.blood         PODML parsing, timing/duration parsing, speech units
validate.blood      ids, assets, pronunciation regexes, outputs, paths, dates
speech.blood        pronunciation rules, priming conflicts, sentence splitter
providers.blood     provider registry, talkmaster.toml, ${VAR}, keys, endpoints
tts.blood           unit jobs, cache keys, synthesis pipeline, voice guard
tts_providers.blood HTTP providers (OpenAI/Gemini/ElevenLabs/OpenRouter), Apple say
tts_pitch.blood     WAV I/O, pitch measurement, sidecars
timeline.blood      sequence/parallel resolution, anchors, chapters, ads
mix.blood           ffmpeg filter graph, buses, ducking, loudness, postproduction
covers.blood        generated covers: card and remote (OpenAI/Gemini/OpenRouter)
font.blood          TrueType parser and scanline glyph rasteriser
image.blood         font discovery and image provider policy
encode.blood        ffmpeg encoding, chapter metadata, cues sidecar
bom.blood           bill of materials (Markdown and JSON)
```

### Timing

The timeline is resolved after synthesis, because anchors such as
`begin="intro.end-1.2s"` need real durations. Sequences place children one
after another; parallel groups start them together and end according to
`endsync`. Elements with an `id` can be referenced from anywhere, including
forward references. Cycles are rejected.

### Speech units

One `<speech>` is one synthesis request, split further at `<isolate/>` and at
declared priming conflicts. Each unit is cached by a hash of its text, voice
identity, style, speed, pitch, and language; changing any of them produces a
new request, changing position or timing does not.

Units are independent and content-addressed, so the assignment back to the
timeline is sequential and deterministic. `--jobs` (or `TALKMASTER_JOBS`) is
accepted; the Blood port currently runs synthesis jobs sequentially.

Every request carries the unit's language (speech, voice, or episode `lang`);
providers that take instructions (`openai`, `openai-compatible`, `openrouter`)
get a short directive appended (`Sprich Deutsch.`).

### Voice and duration guards

The voice guard measures the fundamental frequency of every network-backed
unit and holds it against the median of the same speaker's units so far. An
outlier beyond 25 % is fetched again, at most twice, and the attempt closest to
the speaker stays. A reference only exists after three accepted units. Units
that stay off produce a warning instead of an error. `--no-voice-guard` keeps
every take; Apple and silent backends are never judged.

A second guard holds every network take against its text: speech runs between
roughly 25 and 8 characters per second, so a clip far outside that range is
retried at most twice, then fails with its text.

### Providers

| Kind | Request | Auth | Style field | Default base URL | Environment |
| --- | --- | --- | --- | --- | --- |
| `openai` | `POST {base}/audio/speech` | `Authorization: Bearer` | `instructions` (not sent for `tts-1`/`tts-1-hd`) | `https://api.openai.com/v1` | `OPENAI_API_KEY`, `OPENAI_BASE_URL` |
| `gemini` | `POST {base}/models/{model}:generateContent` | `x-goog-api-key` | `parts[].speech_metadata.style` | `https://generativelanguage.googleapis.com/v1beta` | `GEMINI_API_KEY` or `GOOGLE_API_KEY`, `GEMINI_BASE_URL` |
| `elevenlabs` | `POST {base}/text-to-speech/{voice_id}?output_format=pcm_24000` | `xi-api-key` | – | `https://api.elevenlabs.io/v1` | `ELEVENLABS_API_KEY`, `ELEVENLABS_BASE_URL` |
| `openrouter` | `POST {base}/audio/speech` | `Authorization: Bearer` | `instructions` and `language`; prompt-voice models embed the style in `input` | `https://openrouter.ai/api/v1` | `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL` |
| `openai-compatible` | `POST {base}/audio/speech` | `Authorization: Bearer` when a key is set | `instructions` | none, required | `TALKMASTER_TTS_ENDPOINT`, `TALKMASTER_TTS_API_KEY` |
| `apple` | local `say` | – | – | – | – |
| `silent` | – | – | – | – | – |

`TALKMASTER_TTS_API_KEY` is also the fallback key for every keyed kind.
`TALKMASTER_TTS_ENDPOINT` is the fallback base URL for the OpenAI-shaped kinds
and the required base URL for `openai-compatible`. A request is retried for
429, 5xx and transport failures, with growing pauses; every other failure is
reported at once with the provider's own message when it has one.

Enhanced mode reads `talkmaster.toml` next to the document, or a file named
with `--config` / `TALKMASTER_CONFIG`:

```toml
[providers.local]
kind = "openai-compatible"
base_url = "http://localhost:8000/v1"
api_key_env = "LOCAL_TTS_KEY"

[providers.studio]
kind = "openai"
base_url = "https://api.openai.com/v1"
api_key = "${OPENAI_API_KEY}"
```

`${VAR}` is expanded in `base_url`, `api_key`, and `api_key_env`; `kind` is
literal and unknown keys or kinds are errors. Entries may shadow built-in
names. Resolution is field by field: the config entry, then the environment for
that kind, then `TALKMASTER_TTS_ENDPOINT` / `TALKMASTER_TTS_API_KEY`, then the
built-in default base URL. A base URL ending in `/audio/speech` is reduced to
its base. `--tts` overrides the provider for every voice.

### Mixing

Voices, music/effects, and beds are mixed as separate buses. Beds duck under
voice using a sidechain compressor with a 120 ms release. Fades, gains, trims
and playback speed are applied per clip. A looping bed is crossfaded against
itself by 20 ms and read without an end and cut at its resolved length.

The programme is mixed in two-minute windows (sequentially in the Blood port).
Postproduction runs once over the joined programme: high-pass, low-pass,
equalizer (peak/shelf), compressor, and limiter in document order, then
loudness normalisation via an EBU R128 measurement and one constant gain, with
the final true-peak limiter a decibel under the ceiling.
`TALKMASTER_KEEP_PARTS=1` keeps the intermediate part files.

### Generated covers

```xml
<show name="Zwei Mikrofone">
  <artwork src="card" color="#1d2a35" credit="Cover generated by talkmaster"/>
</show>

<show name="Zwei Mikrofone">
  <artwork src="auto" prompt="flat illustration, two microphones on a warm desk, no text"
           provider="openai" model="gpt-image-2.5-flare"
           credit="Cover generated with gpt-image-2.5-flare"/>
</show>
```

`src="card"` draws a 1400×1400 card locally: solid background, the show name
wrapped and centred (up to four lines, then an ellipsis), the programme length
as `H:MM:SS` or `M:SS`, and the footer
`Generated using PODML.org by Talkmaster.org [GPLv3]`, scaled to fill the width
between the 60 px margins and anchored above the bottom margin. `color` is
`#rrggbb` (default `#80C460`) and dark backgrounds switch text to white.

`src="auto"` sends a prompt to an image model. `prompt`, `provider`, and `model`
are required; providers are `openai`, `openai-compatible`, `gemini`, and
`openrouter`. Covers are square; requests are not retried (image generation is
billed) and wait up to 300 seconds.

Both variants are produced after mixing and before encoding, because the card
needs the programme length. The result is content-addressed in
`.talkmaster/cache/images/<hash>.png` and the render points the show artwork at
it. `--force` regenerates the cover.

### Bill of materials

`talkmaster bom` walks the document and prints every asset it references — the
cover, pools and their items, inline sounds, beds, and chapter images — with
the credits that apply. Pool-level credits fill in where an item has none. A
generated cover is listed as `card` or `auto`; an `auto` cover also carries its
prompt and model. Default output is a Markdown table; `--json` emits JSON;
`--out` writes to a file.

### Outputs and cues

Every `<output>` is encoded from the same mix. MP4 outputs can carry chapter
marks and embedded artwork. Next to each output, talkmaster writes
`<file>.cues.json` with resolved chapter times, advertising positions, shownotes
and artwork/chapter-image credits.

`video="WIDTHxHEIGHT"` turns an MP4 output into a video: the `image` on the
output or the show artwork covers the frame, padded with a blurred copy when
the aspect ratio differs (10 fps, H.264, `faststart`, audio unchanged).

## Tests

```sh
blood test
```

The suite runs with real files, the system font and synthetic audio in temp
directories and does not call any speech or image API. CI also installs ffmpeg
and a DejaVu font and runs an end-to-end silent render.

## Blood port notes

- **Native card renderer.** The upstream Rust renderer used `fontdue` for glyph
  rasterisation and piped a PPM through ffmpeg to get PNG. This port parses
  TrueType tables (`head`, `hhea`, `maxp`, `hmtx`, `cmap` formats 4/12, `loca`,
  `glyf` including composite glyphs) in Blood, rasterises quadratic outlines
  with scanline winding-number coverage, draws into an RGB canvas and encodes
  PNG with `pkg/image`. It needs no ffmpeg `drawtext`/freetype build.
- **Sequential execution.** Synthesis, mixing windows and output encoding run
  one at a time instead of on a thread pool; results and caches are identical.
  `--jobs` / `TALKMASTER_JOBS` are parsed and accepted.
- **HTTP client.** Provider calls use `pkg/http`'s `ClientFetch` layer with
  cleartext and private-address access enabled so local `openai-compatible`
  endpoints work. Retries, timeouts (120 s speech, 300 s images), User-Agent
  and OpenRouter attribution headers match upstream.
- **Flat node arena.** Timeline nodes live in a vector with index children
  rather than a recursive enum; this keeps Blood ownership simple while
  preserving timing, anchor and serialization semantics.
- **Temporary WAV conversion.** Converting a RIFF response to 24 kHz mono PCM
  goes through sibling temp files passed to ffmpeg instead of stdin/stdout
  pipes.
- **`to_mix_rate`/Apple WAV handling** uses a temporary file next to the cache
  file and deletes it after every attempt.
- Cues JSON is emitted by a small pretty-printer with compact numbers instead
  of serde; field names, omission of empty optionals and structure match.

## Known gaps

- `<say-as>` is recognized, validated, and reported as a warning, but not yet
  transformed into spoken words.
- `pitch` is validated and part of the cache key, but not applied; `speed` is
  applied with `atempo` inside 0.5–2.
- Priming splits use a simple sentence splitter; abbreviations such as `Dr.`
  count as sentence ends.
- `endsync="first"` is implemented as "earliest child end"; a bed cannot be the
  `endsync` target.
- Only `mp4` carries chapters/artwork; other containers ignore them. Video
  outputs come from `mp4` only.
- Gemini runs single-speaker; one request per unit.
- Provider configuration is per provider, not per voice.
- No feed generation, upload, or chapter-image URL rewriting.
- Progress logs are emitted at the stage level (`-v`); per-unit/per-clip
  `-vv`/`-vvv` detail is lighter than upstream.

## License

GPL-3.0-or-later. See `LICENSE`. This is a re-implementation of talkmaster;
upstream talkmaster is also GPL-3.0-or-later.
