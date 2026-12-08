---
name: "vrd"
short_name: "vrd"
title: "Changelog: vrd releases up to 0.0.15 | vrd"
description: "What changed in vrd's recent releases, from the Xoshiro256++ rewrite in 0.0.10 to 0.0.15, with links to the full changelog."
keywords: "vrd changelog, vrd releases, vrd 0.0.15, vrd 0.0.12, vrd 0.0.11, vrd 0.0.10"
author: "Sebastien Rousseau"
date: "2026-12-04"
news_publication_date: "2026-12-04"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Changelog"
headline: "vrd releases up to 1 December 2026"
lead: "The recent releases, summarised from the project's CHANGELOG.md, dated by crates.io and GitHub."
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
## 0.0.15, 1 December 2026

- The minimum Rust version is 1.89 (was 1.70 in the manifest; rand 0.10
  already needed 1.85). No API change, and the output for a given seed is
  the same as in 0.0.12.
- `chacha20` moves off the yanked 0.10.0 to 0.10.2, and `rand` to 0.10.4.
- Security reports go first to GitHub's private vulnerability reporting.
- The first crates.io release since 0.0.12, so it also carries the
  dependency updates of 0.0.13 and 0.0.14.

## 0.0.14, 11 October 2026 (GitHub only)

- Dependency update: `rand` 0.10.3. Not published to crates.io.

## 0.0.13 (not released)

- Security updates to the transitive dependencies `anyhow` and
  `crossbeam-epoch`. Recorded in the CHANGELOG; there is no tag or
  crates.io release.

## 0.0.12, 28 May 2026

- No API changes. Every public item is documented, enforced with
  `#![deny(missing_docs)]`, and private items carry doc comments too.
- Six fuzz targets, packaging templates, and long-form documentation in
  `doc/`: architecture, testing, policies, user guide and migration guides.

## 0.0.11, 28 May 2026

- New backends and features: PCG32 and PCG64 (`pcg`), ChaCha20 (`crypto`),
  Halton, Sobol and Van der Corput sequences (`quasirandom`), SIMD byte fills
  (`simd`), the `Distribution<T>` trait, `Random::split()` and
  `Random::fill_array`.
- `normal()` uses the Ziggurat method, about four times faster, and its
  output changes for a given seed.
- `Random` no longer derives `Eq`, `Hash`, `Ord` or `PartialOrd`.

## 0.0.10, 29 April 2026

- Xoshiro256++ becomes the default generator.
- `no_std` without an allocator, checked in CI on Cortex-M and WebAssembly.
- rand 0.10's traits, unbiased ranges, 24-bit and 53-bit floats, UUIDs,
  hex and base64 tokens, and iterator adapters.
- The `logging` feature and the serialisation helpers are removed.

## Where is the full history?

Every change is in
[CHANGELOG.md](https://github.com/sebastienrousseau/vrd/blob/main/CHANGELOG.md),
and the releases are on
[GitHub](https://github.com/sebastienrousseau/vrd/releases) and
[crates.io](https://crates.io/crates/vrd/versions).
