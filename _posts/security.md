---
name: "vrd"
short_name: "vrd"
title: "Security: reporting, backends and promises | vrd"
description: "How to report a vulnerability in vrd, why the default generator is not for secrets, when to use ChaCha20, and where unsafe code is allowed."
keywords: "vrd security, secure random Rust, ChaCha20 vrd, predictable rng, vrd vulnerability report"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Security"
headline: "Which generator to trust with what"
lead: "vrd is fast by default and secure only when you ask. This page says where the line is."
nav_security: "true"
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
## How do I report a vulnerability?

Privately, through
[GitHub's private vulnerability reporting](https://github.com/sebastienrousseau/vrd/security/advisories/new),
as vrd's [security policy](https://github.com/sebastienrousseau/vrd/security/policy)
asks.
Please do not open a public issue. The policy aims to acknowledge a report
within 72 hours and to give a timeline for a fix within a week. If a
published version is affected, it is yanked from crates.io and a fixed
release follows within 7 days.

## Which generator can I use for secrets?

Only ChaCha20, from the `crypto` feature:

```rust
use vrd::Random;

let mut rng = Random::new_secure();     // ChaCha20, seeded by the OS
let token = rng.base64_token(32);       // 256 bits
```

Xoshiro256++, the Mersenne Twister, PCG32 and PCG64 are deterministic
functions of their seed: anyone who sees enough of their output can predict
what comes next. Do not use them for session tokens, API keys, password-reset
links, CSRF tokens, nonces or initialisation vectors. vrd's ChaCha20 backend
wraps `rand_chacha` from the rand project rather than implementing the cipher
itself.

## What does vrd not promise?

- **Constant-time execution.** The backends are not designed to resist
  timing side channels, and vrd's code paths have not been audited for it.
- **Cryptographic security on any backend but ChaCha20.**
- **A third-party audit.** vrd has not had one.

## Where is unsafe code allowed?

The crate denies `unsafe` code. The one module allowed to use it is
`xoshiro_simd`, for the NEON and AVX2 intrinsics behind the `simd` feature,
with a `SAFETY:` comment on each block.

## What is checked?

- Fuzzing: six cargo-fuzz targets cover seeding each backend, array fills,
  bounded ranges and quasi-random sequences. They run locally
  (`make fuzz-quick`), not in CI.
- CI builds the `no_std` core for Cortex-M and WebAssembly, tests the optional
  features on Linux and the SIMD path on Linux and macOS, and runs
  `cargo audit`.
- `cargo deny` checks licences and advisories (`make deny`).

## How do I check what I downloaded?

Cargo records the SHA-256 of every crate it downloads in `Cargo.lock` and
checks it against the registry. To compare by hand:

```bash
curl -s https://crates.io/api/v1/crates/vrd/0.0.15 | jq -r '.version.checksum'
```

The v0.0.15 tag is signed; the crate and release files are not signed
yet, and the repository's
[pkg/VERIFY.md](https://github.com/sebastienrousseau/vrd/blob/main/pkg/VERIFY.md)
describes the signing it plans.
