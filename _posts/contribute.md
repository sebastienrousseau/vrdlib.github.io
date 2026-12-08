---
name: "vrd"
short_name: "vrd"
title: "Contributing to vrd: checks and conventions | vrd"
description: "How to contribute to vrd: the four checks every pull request passes, test coverage, signed commits, commit conventions and how contributions are licensed."
keywords: "contribute to vrd, vrd pull request, vrd contributing guide"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Contributing"
headline: "Contributing to vrd"
lead: "A summary of the project's contributing guide; the guide in the repository is the reference."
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
## What every pull request passes

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo build --no-default-features
```

The contributing guide also recommends `cargo audit`,
`cargo run --example all` to run every example, and the Cortex-M check
`cargo check --target thumbv7em-none-eabihf --no-default-features`.

- New behaviour comes with new tests in the same pull request, and every
  file stays at or above 98% region coverage (`cargo llvm-cov`).
- A new dependency needs a reason in the pull request.
- The pull request body has `## Summary` and `## Test Plan` sections, and the
  title stays under 70 characters.

## Signed commits and conventions

Sign every commit (`git commit -S`). Commit messages follow
[Conventional Commits](https://www.conventionalcommits.org/), with `!` for a
breaking change, and each commit holds one logical change. Report a bug as an
[issue](https://github.com/sebastienrousseau/vrd/issues) with a few lines
that reproduce it, the expected and actual output, and your Rust version.
Security problems go through the private channel on the
[security page](/security/). The full guide is
[CONTRIBUTING.md](https://github.com/sebastienrousseau/vrd/blob/main/CONTRIBUTING.md).

## Licence of contributions

By contributing you agree that your work is dual-licensed under Apache-2.0 or
MIT, matching the crate.

## Improving this website

The source of vrdlib.com is in the
[vrdlib.github.io repository](https://github.com/sebastienrousseau/vrdlib.github.io).
Report a mistake on the site there, or through the [contact page](/contact/).
