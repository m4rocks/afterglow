# How to use afterglow

afterglow runs a Gleam web app written for the Erlang target as a Cloudflare
Worker. This guide builds a small wisp app with `afterglow.serve`, links it with
Binaryen, and runs it locally with Wrangler or Bun.

> [!WARNING]
> afterglow is an experimental research preview and not for production use. See
> [About afterglow](about.html) for what it doesn't support.

## Prerequisites

- Gleam
- Erlang/OTP 28 or 29
- rebar3
- Node.js 22 or newer
- `wasm-merge` and `wasm-opt` from [Binaryen](https://github.com/WebAssembly/binaryen) (the commands below run Binaryen 132 via `npx`)
- Bun (optional, to run the Worker locally without Wrangler)

The Hex package ships a prebuilt compiler for Linux and macOS (x64 and arm64)
and Windows (x64), so Rust isn't needed.

## 1. Create the app

```sh
gleam new my_app
cd my_app
gleam add afterglow wisp
```

Ensure `target = "erlang"` is set in `gleam.toml`.

## 2. Write a handler

Export `start/0` from your module (here `src/my_app.gleam`) and pass a
[wisp](https://hexdocs.pm/wisp) handler to `afterglow.serve`:

```gleam
import afterglow
import wisp

pub fn start() {
  afterglow.serve(handle)
}

fn handle(_req: wisp.Request) -> wisp.Response {
  wisp.ok() |> wisp.string_body("hello from afterglow")
}
```

## 3. Build the Worker

Compile the project to BEAM, then compile every function `start/0` reaches
(including the OTP modules it calls) into one Wasm module. Pick the compiler
binary in `priv/bin/` that matches your platform:

```sh
gleam build
priv=build/packages/afterglow/priv
chmod +x $priv/bin/afterglow-linux-x64
beams=()
for d in build/dev/erlang/*/ebin; do beams+=(--beams "$d"); done
for app in stdlib kernel erts; do
  beams+=(--beams "$(erl -noshell -eval "io:put_chars(code:lib_dir($app)), halt().")/ebin")
done
mkdir -p build/afterglow dist
$priv/bin/afterglow-linux-x64 build --rt $priv/afterglow_runtime.wasm \
  --entry my_app:start/0 "${beams[@]}" -o build/afterglow/app.wasm
```

Link the module with the runtime, optimise it, and copy the Worker glue next to
it:

```sh
features="--enable-tail-call --enable-bulk-memory --enable-nontrapping-float-to-int
  --enable-sign-ext --enable-mutable-globals --enable-reference-types --enable-multivalue"
npx -p binaryen@132.0.0 wasm-merge $features \
  $priv/afterglow_runtime.wasm afterglow_runtime build/afterglow/app.wasm app \
  -o build/afterglow/merged.wasm
npx -p binaryen@132.0.0 wasm-opt $features -O3 build/afterglow/merged.wasm -o dist/app.wasm
cp $priv/index.mjs $priv/host.mjs dist/
```

`dist/` now contains:

- `app.wasm`: your app and the afterglow runtime, compiled to WebAssembly
- `index.mjs`: the Worker entry, which passes each request to `app.wasm` through `host.mjs`
- `host.mjs`: the code that runs `app.wasm` and converts requests and responses

## 4. Run and deploy with Wrangler

Add `dist/wrangler.jsonc`:

```jsonc
{
  "name": "my-app",
  "main": "index.mjs",
  "compatibility_date": "2025-08-06"
}
```

Run locally or deploy from `dist/`:

```sh
npx wrangler dev
npx wrangler deploy
```

## Run with Bun

`index.mjs` uses `import wasm from "./app.wasm"`, which is how Cloudflare
Workers load WebAssembly. To call `dist/` directly from Bun without Wrangler,
register a small plugin:

```ts
import { plugin } from "bun";
import { readFileSync } from "node:fs";

plugin({
  name: "afterglow-assets",
  setup(build) {
    build.onLoad({ filter: /app\.wasm$/ }, (args) => ({
      exports: { default: new WebAssembly.Module(readFileSync(args.path)) },
      loader: "object",
    }));
  },
});

const { default: worker } = await import("./dist/index.mjs");
const response = await worker.fetch(new Request("http://localhost/"));
console.log(response.status, await response.text());
```

```sh
bun run your_script.ts
```

## Environment variables

String values in the Worker's `env` object (such as `vars` in `wrangler.jsonc`,
`.dev.vars`, or secrets set via `npx wrangler secret put`) reach your app as its
environment, so `envie` reads them as usual. Bindings don't.

```gleam
import envie
import wisp

pub fn handle(_req: wisp.Request) -> wisp.Response {
  let secret = envie.get_string("SECRET_KEY", "NONE")
  wisp.ok() |> wisp.string_body(secret)
}
```

## Next steps

Read [About afterglow](about.html) for what works today and what doesn't, or
[Benchmarks](benchmarks.html) for performance numbers against `erl` and Gleam's
JavaScript target.
