# Blood port limitations

This document records what is missing or different in this Blood implementation
compared to the upstream Rust [`talkmaster`](https://github.com/rmoriz/talkmaster)
0.2.0, and why.

There are two different categories of gaps.

## 1. Gaps inherited from the Rust version

These are not missing because of the Blood port — the upstream Rust project also
leaves them unimplemented and documents them under “Known gaps”:

- `<say-as>` is validated and warns, but is not spoken.
- `pitch` is validated/cache-keyed but not applied; `speed` is applied with
  `atempo` only in 0.5–2.
- Priming splits use a simple sentence splitter, so `Dr.` counts as a sentence
  end.
- `endsync="first"` means earliest child end; a bed cannot be an `endsync`
  target.
- Chapters/artwork only for MP4; video only from MP4.
- Gemini is single-speaker with one request per unit.
- Provider configuration is per provider, not per voice.
- No feed generation/upload/chapter URL rewriting.

We kept those for parity rather than expanding scope.

## 2. Actual differences in the Blood port

These are places where the Blood implementation is less complete than the Rust
one.

### Parallelism

- Rust synthesizes speech units in parallel with `--jobs` /
  `TALKMASTER_JOBS`, mixes two-minute windows in parallel, and encodes outputs
  in parallel.
- Blood runs synthesis, mix windows and encoding sequentially. `--jobs` is
  parsed but ignored.
- **Why:** Blood’s ownership/concurrency APIs are stricter and pre-alpha;
  sequential code gave deterministic behavior and much simpler ownership, with
  no output difference. It is slower on long episodes.

### Verbose logging and debug hooks

- Rust `-vv` logs every unit/cache decision and timeline clip; `-vvv` logs
  every ffmpeg command; `TALKMASTER_DEBUG` prints ffmpeg commands.
- Blood only logs stages (`-v`) and postproduction count (`-vv`);
  `TALKMASTER_DEBUG` is not implemented.
- `TALKMASTER_KEEP_PARTS` works, but without the intermediate-path log line.
- **Why:** Low functional value relative to propagating `Stdio`/verbosity
  through every pipeline function; deliberately scoped down and documented.

### Card renderer implementation

- Rust uses `fontdue` for glyph rasterization and ffmpeg to convert a PPM to
  PNG.
- Blood has no `fontdue` package, and the local ffmpeg build lacks
  `drawtext`/freetype, so a TrueType parser and scanline rasterizer was
  implemented in `font.blood` and PNG encoding goes through `pkg/image`.
- Consequences:
  - TrueType `.ttf` fonts work (including composite glyphs like umlauts), but
    CFF/OpenType `.otf` fonts that fontdue could parse are not supported.
  - Some rare TrueType composite behavior (point-matching composite arguments,
    font hinting/variation axes) is ignored; glyph metrics are unhinted, so
    pixels may differ slightly from Rust’s card at the same settings.
  - No PPM temp file and no ffmpeg `drawtext` dependency.
- **Why:** It was the only way to get correct card rendering cross-platform
  without adding C FFI or relying on ffmpeg features unavailable locally and
  unpredictably available in static builds.

### Apple `say` invocation and temp files

- Rust pipes text into `say` via stdin and uses a PID-unique temp filename.
- Blood passes the text as the last argument to `say` and uses fixed temp names
  next to the cache file (`*.say.wav`, `*.in.wav`, `*.out.pcm`).
- Consequences:
  - Very long individual units could hit argv limits.
  - Text beginning with `-` could theoretically be parsed as an option by
    `say`.
  - Two concurrent `talkmaster` processes rendering the same document could
    collide on conversion temp files.
- **Why:** `std.sys.Process.run_status` has no stdin pipe; using `spawn_stdin`
  and process-unique names was extra port work not needed for normal
  single-process renders. This is the main edge-case regression to fix next.

### HTTP client behavior

- Rust uses `reqwest`, which follows redirects and pools connections.
- Blood uses `pkg/http`’s `ClientFetch`: single-hop, no redirect following,
  fresh connection per request. A provider returning a 3xx would currently
  fail instead of being followed.
- Timeouts also differ slightly: total request timeout is 120 s speech / 300 s
  image, but connect/header/idle phases are capped at 10/30/30 s rather than
  only bounding the total.
- **Why:** `ClientFetch` was the simplest layer that allowed cleartext
  `http://` and private/local endpoints for `openai-compatible`; retries, auth
  headers, User-Agent, and OpenRouter attribution are preserved.

### CLI compatibility details

- Rust uses Clap; Blood has a hand-written parser.
- Missing: `--flag=value` syntax, per-subcommand `--help`, Clap’s exact
  error/help text, and some short-flag clustering.
- **Why:** Avoided bringing in derive-generated CLI code and kept the
  documented syntax exact; the three commands and all documented flags work.

### XML parser strictness edge cases

- Blood builds a tree on `pkg/xml`’s scanner.
- roxmltree also validates namespace prefixes on every element and has no
  16 MiB token-size limit; Blood checks the root namespace but skips prefix
  binding checks, and the scanner caps a single token at 16 MiB.
- **Why:** `pkg/xml` is a token scanner, not a DOM; for valid PODML 1 documents
  behavior matches. It would only matter for malformed namespaced input or one
  astronomically long text node.

### Minor formatting/message differences

- Cues JSON and BOM JSON are emitted by a small manual pretty-printer rather
  than serde; structure and fields match, but indentation/float formatting can
  differ.
- Some IO/config error messages omit the OS error detail (e.g. missing config
  says `configuration path: cannot read file` rather than including `No such
  file`).
- Written files inherit `std.sys.Fs.write`’s atomic temp behavior/mode (often
  `0600`) rather than Rust `std::fs::write`’s normal umask-based mode.
- Voice-guard reference ordering is deterministic sequentially rather than
  depending on parallel finish order.
