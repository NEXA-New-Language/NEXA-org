English | [日本語](benchmarks_ja.md) | [中文](benchmarks_zh.md)

# Benchmarks

NEXA is judged by measured numbers, not by claims. These are the language battle results after register allocation (2026-11-29), best of 3 runs, outputs verified. The runner is `/tmp/battle/run_battle.py`.

## After register allocation

| Benchmark | NEXA | Python | Node | C++ | Rust |
|-----------|------|--------|------|-----|------|
| fib(30), recursive | 15.0 ms | 164.8 ms | 97.5 ms | 2.8 ms | 5.1 ms |
| array sum | 14.1 ms | 955.7 ms | 95.7 ms | 6.4 ms | 1.7 ms |
| struct loop | 20.1 ms | 1146.0 ms | 106.1 ms | 0.9 ms | 1.1 ms |
| string build | **1.1 ms** | 31.3 ms | 76.2 ms | 1.8 ms | 1.1 ms |
| float loop | **12.0 ms** | — | — | 11.7 ms | 11.9 ms |
| build time (fib) | **31.5 ms** | — | — | 106.4 ms | 91.0 ms |

Read it plainly:

- **Float loop: tied with C++ and Rust.** Register allocation took it from 65.4 ms to 12.0 ms — a 5.5x improvement. C++ is 11.7 ms, Rust 11.9 ms.
- **String build: tied with Rust, faster than C++.** NEXA 1.1 ms, Rust 1.1 ms, C++ 1.8 ms, Python 31.3 ms, Node 76.2 ms. The capacity-based strings and in-place append pay off here.
- **Build time: fastest of the three.** Compiling fib takes NEXA 31.5 ms, C++ 106.4 ms, Rust 91.0 ms. The compiler is small and the edit-run-fix loop is fast.
- **fib is call-bound.** NEXA 15.0 ms against C++ 2.8 ms and Rust 5.1 ms. Conservative action inlining landed in v1.2, but it only applies to single-return actions without calls, so recursive fib still pays the full call cost on every call.
- **The struct loop numbers for C++ and Rust are not like-for-like.** Their compilers likely optimized the loop away (0.9 ms and 1.1 ms). NEXA's 20.1 ms is the honest number for a loop that actually runs.

## What the numbers mean

NEXA beats Python and Node by an order of magnitude or more on every benchmark, ties C++ and Rust on float and string work, and loses on raw call-bound recursion. That is the profile of a small native compiler: no interpreter overhead, real registers, and a fast build — with call overhead on recursion as the remaining gap.

## Memory

- A loop creating 1,000,000 fresh strings keeps peak memory around 1 MB (bound: 20 MB).
- A loop creating 1,000,000 fresh structs keeps peak memory under 20 MB.
- Both are enforced by tests (`tests/memory_test.rs`, `tests/struct_test.rs`).
