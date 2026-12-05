# arinsal-bench

Benchmarks that compare [Arinsal](https://github.com/arinsal-io/arinsal) and
Erlang/OTP with Go and Rust.

The Arinsal repository keeps only the benchmarks that compare Arinsal with
ERTS. This repository holds the cross-language ones:

- `kernels/`, `go/`, `rust/`: the same CPU and data-structure kernels in
  Erlang, Go and Rust; `compare.py` (or `run.sh`) runs them and compares the
  results with `baseline/`.
- `matrix/`: a wider matrix of workloads in Erlang and Go, with distribution
  round-trip probes in `matrix/dist/`.
- `http/`: matching HTTP services in Elixir (Bandit), Go and Rust, and a load
  runner (`run.py`, `scenario.js`).
- `elixir/`: pointer to the Benchee suites in
  [arinsal-demo](https://github.com/arinsal-io/arinsal-demo).

The scripts are being moved from the Arinsal source tree to this repository.
Until that is done, some of them still expect an Arinsal checkout and build.
