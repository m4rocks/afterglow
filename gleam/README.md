# afterglow

Runs Gleam web apps on Cloudflare Workers. afterglow compiles your app's BEAM
bytecode to WebAssembly ahead of time and links it with a small Rust runtime.

afterglow is an experimental research preview: it is not for production use,
and breaking changes will come without notice.

Add `afterglow` to a Gleam project that builds with `target = "erlang"`.
[How to use afterglow](https://hexdocs.pm/afterglow/how-to-use.html) covers the
full build: compiling to BEAM, linking with Binaryen, running with `wrangler`,
and calling the Worker locally with Bun.

The package holds `afterglow.serve`, which runs a wisp handler from your
`start/0`:

```gleam
pub fn start() {
  afterglow.serve(handle)
}
```

Its `priv/` directory holds the runtime, a compiler for Linux and macOS (x64 and
arm64) and Windows (x64), and the Worker glue that goes next to `app.wasm`:
`index.mjs` and the `host.mjs` it imports.

Some OTP functions aren't implemented yet. The build lists the ones your app
reaches, and a request that calls one gets a 500 naming it.
[Differences from Erlang](https://github.com/m4rocks/afterglow#differences-from-erlang)
lists the current limits.

- [How to use afterglow](https://hexdocs.pm/afterglow/how-to-use.html)
- [About afterglow](https://hexdocs.pm/afterglow/about.html)
- [Benchmarks](https://hexdocs.pm/afterglow/benchmarks.html)
- Source: [github.com/m4rocks/afterglow](https://github.com/m4rocks/afterglow)
- Issues: [github.com/m4rocks/afterglow/issues](https://github.com/m4rocks/afterglow/issues)
- License: GPL-3.0-or-later
