# About afterglow

afterglow compiles a Gleam app's BEAM bytecode to WebAssembly ahead of time and links it with a
small runtime written in Rust, so an app written for the Erlang target runs as a Cloudflare Worker.
Its source is at [m4rocks/afterglow](https://github.com/m4rocks/afterglow).

> [!WARNING]
> afterglow is an experimental research preview. It can build apps for Cloudflare Workers, but it
> is not for production use. It runs a subset of OTP with different process semantics from the BEAM,
> and the runtime and these docs will change without notice.

New to afterglow? [How to use afterglow](how-to-use.html) walks through building and running an app
with `afterglow.serve` and `wrangler`.

## How it works

afterglow starts from your project's BEAM bytecode, built with `gleam build`, then compiles every
function your handler can reach, including the parts of OTP's `stdlib`, `kernel` and `erts` it
calls, into one `app.wasm`. Nothing interprets bytecode at request time, and one Wasm instance
serves many requests.

afterglow is not Erlang/OTP. Some behaviour matches because the input is the same bytecode:
integers have arbitrary precision, binaries and bitstrings match the way they do on the BEAM, and
afterglow's tests compare `gleam_stdlib`'s output with real `erl`. Processes are different. afterglow
schedules them cooperatively, with no preemption, and they share one heap with no isolation between
them. The README's [design section](https://github.com/m4rocks/afterglow#design) explains how
afterglow works, and
[Differences from Erlang](https://github.com/m4rocks/afterglow#differences-from-erlang) lists
every difference. The list below covers the ones you're most likely to meet.

afterglow is slower than erl at most computation, and much slower with large maps and big integers.
[Benchmarks](benchmarks.html) compares it with erl and Gleam's JavaScript target.

## Limitations

- **Missing functions.** Some OTP functions and NIFs aren't in afterglow yet. The build lists the
  ones your app reaches and still builds. A request that calls one gets a 500 whose body names it,
  such as `{"error":"afterglow does not implement crypto:mac/4"}`.
- **`crypto`:** only `crypto:strong_rand_bytes/1`. `gleam_crypto` hashes through `crypto:hash_init/1`,
  `crypto:hash_update/2` and `crypto:hash_final/1` and signs through `crypto:mac/4`, which are all
  missing, so hashing, HMAC, and wisp's signed cookies and sessions don't work yet.
- **No `ets` and no `re`.** Libraries that use ETS tables or regular expressions (`gleam_regexp`)
  fail with a missing-function 500.
- **`erlang:phash2`** returns different values from Erlang/OTP, and small maps with atom keys can
  iterate in a different order.
- **Deep recursion.** Non-tail recursion deeper than about 12,000 calls overflows the stack. That
  request gets a 502 and the next one works.
- **Request-scoped processes.** You can spawn processes and send messages within a request, but they
  end with it. Processes aren't preempted: one that loops without receiving blocks the others.
- **No file responses.** A `wisp.File` body returns 501.
- **No OS access:** no ports, `os:cmd/1`, distributed Erlang or hot code loading, and no file system.
- **No outbound HTTP** from Erlang code yet.

Planned fixes are tracked in [m4rocks/afterglow issues](https://github.com/m4rocks/afterglow/issues).

## Practical guidance

- **Read the build output.** The list of missing functions tells you which code paths will fail
  before a request hits them.
- **Prefer pure Gleam and pure Erlang dependencies.** NIF-backed libraries are the most likely to be
  missing.
- **Keep state outside the request**, in a database or KV store.

Have a use case that needs something not listed here? Open an issue in
[m4rocks/afterglow](https://github.com/m4rocks/afterglow/issues).
