---
name: "vrd"
short_name: "vrd"
title: "Performance: published timings per backend | vrd"
description: "Measured vrd timings per backend for u32 and u64 draws, the Ziggurat normal, SIMD byte fills, split and quasi-random points, and how to reproduce them."
keywords: "vrd benchmark, Rust rng performance, Xoshiro256++ speed, PCG speed, SIMD fill_bytes"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Performance"
headline: "How long each operation takes"
lead: "Published measurements from the vrd repository, with the machine and release they came from."
nav_docs: "true"
brand_name: "vrd"
brand_id: "vrd"
logo_url: "/logo.svg"
product_description: "Random number generator library for Rust: Xoshiro256++ by default, with optional Mersenne Twister, PCG, ChaCha20 and quasi-random backends, for std, no_std and WebAssembly."
product_os: "Linux, macOS, Windows"
product_language: "Rust"
product_license: "[\"https://www.apache.org/licenses/LICENSE-2.0\", \"https://opensource.org/licenses/MIT\"]"
repo_url: "https://github.com/sebastienrousseau/vrd"
package_url: "https://crates.io/crates/vrd"
api_docs_url: "https://docs.rs/vrd"
author_type: "Person"
author_name: "Sebastien Rousseau"
author_url: "https://sebastienrousseau.com/"
author_same_as: "[\"https://github.com/sebastienrousseau\"]"
footer_feature_1_anchor: "xoshiro256-by-default"
footer_feature_1_label: "Xoshiro256++"
footer_feature_2_anchor: "choosing-a-backend"
footer_feature_2_label: "Backends"
footer_feature_3_anchor: "distributions"
footer_feature_3_label: "Distributions"
footer_feature_4_anchor: "reproducible-sequences"
footer_feature_4_label: "Reproducible sequences"
footer_feature_5_anchor: "quasi-random-sequences"
footer_feature_5_label: "Quasi-random sequences"
footer_feature_6_anchor: "no-std-embedded-and-webassembly"
footer_feature_6_label: "no_std and WebAssembly"
api_docs_label: "API reference on docs.rs"
package_label: "vrd on crates.io"
repo_label: "Source on GitHub"
copyright_year: "2026"
copyright_url: "https://sebastienrousseau.com/"
copyright_holder: "Sebastien Rousseau"
licence_note: "vrd is free software under the Apache License 2.0 or the MIT licence, at your option."
footer_tagline: "Made with ❤️ in London."
nav_feature_1_anchor: "xoshiro256-by-default"
nav_feature_1_title: "Xoshiro256++ by default"
nav_feature_1_desc: "32 bytes of state, seeded from the OS."
nav_feature_2_anchor: "choosing-a-backend"
nav_feature_2_title: "Five backends"
nav_feature_2_desc: "Mersenne Twister, PCG32, PCG64 and ChaCha20 too."
nav_feature_3_anchor: "reproducible-sequences"
nav_feature_3_title: "Reproducible sequences"
nav_feature_3_desc: "Seeds, snapshots and split streams."
nav_feature_4_anchor: "no-std-embedded-and-webassembly"
nav_feature_4_title: "no_std and WebAssembly"
nav_feature_4_desc: "Cortex-M and wasm32 builds checked in CI."
nav_start_desc: "Add the crate and draw a first number."
nav_guide_desc: "Methods, backends and Cargo features."
nav_migration_desc: "From rand, fastrand or an older vrd."
nav_performance_desc: "Published timings per backend."
form_origin: "https://formspree.io"
---
## How fast is each backend?

These are the figures in the repository's
[doc/BENCHMARKS.md](https://github.com/sebastienrousseau/vrd/blob/main/doc/BENCHMARKS.md),
recorded on 28 May 2026 for vrd 0.0.12 with
`cargo bench --features simd,pcg,quasirandom --bench benchmark`: the Criterion
median, through the `Random` type, lower is better.

| Operation | Backend or path | Time |
| :--- | :--- | ---: |
| `rand()` (`u32`) | Xoshiro256++ | 3.09 ns |
| | MT19937 | 3.12 ns |
| | PCG32 | 2.72 ns |
| | PCG64 | 4.26 ns |
| `u64()` | Xoshiro256++ | 3.10 ns |
| | MT19937 | 4.68 ns |
| | PCG32 | 3.72 ns |
| | PCG64 | 4.21 ns |
| `normal(0, 1)` | Ziggurat | 3.71 ns |
| `try_fill_bytes`, 1 KiB | scalar | 138 ns |
| | `simd` | 63.3 ns |
| `try_fill_bytes`, 16 KiB | scalar | 2,188 ns |
| | `simd` | 736 ns |
| `split()` | Xoshiro256++ | 326 ns |
| Halton point, 2 dimensions | | 20.7 ns |
| Sobol point, 2 dimensions | | 1.07 ns |

## What machine was that?

The repository records an Apple Silicon (M-series) machine running macOS 25.5
with stable Rust, in the release profile (`opt-level = 3`, `lto = true`,
`codegen-units = 1`). It does not name the exact chip. Numbers on another
machine will differ; compare runs made on the same one.

## What about statistical quality?

The repository has a harness that pipes each backend's output into the
PractRand test suite (`cargo run --release --example crush --features crush`),
but no results are recorded yet, and CI does not run it. Xoshiro256++,
MT19937, PCG and ChaCha20 are published algorithms; vrd has not published its
own test results for them.

## How do I reproduce them?

From a clone of the repository:

```bash
cargo bench --features simd,pcg,quasirandom --bench benchmark
```

The same suite also times `fastrand` and `rand::rng()` on the same machine.
