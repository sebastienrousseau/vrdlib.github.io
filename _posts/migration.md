---
name: "vrd"
short_name: "vrd"
title: "Migrate to vrd from rand, fastrand or an older vrd | vrd"
description: "How to move from rand or an older vrd release to vrd 0.0.15: the matching calls, the rand traits vrd implements, and the changes to seeded output."
keywords: "vrd migration, rand to vrd, fastrand to vrd, vrd 0.0.6 upgrade"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Migration"
headline: "Moving to vrd, or to a newer vrd"
lead: "The calls that change when you switch from rand, and what changed in vrd since the old site was written."
nav_migration: "true"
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
## From rand 0.10

| rand 0.10 | vrd |
| :--- | :--- |
| `let mut rng = rand::rng();` | `let mut rng = Random::new();` |
| `rng.random::<u32>()` | `rng.rand()` |
| `rng.random_range(0..n)` | `rng.uint(0, n - 1)` |
| `rng.fill_bytes(&mut buf)` | `rng.try_fill_bytes(&mut buf).unwrap()` |
| `slice.choose(&mut rng)` | `rng.choose(slice)` |
| `slice.shuffle(&mut rng)` | `rng.shuffle(slice)` |
| `StdRng::seed_from_u64(s)` | `Random::from_u64_seed(s)` |
| `ChaCha20Rng::from_seed(s)` | `Random::from_secure_seed(s)` (`crypto`) |
| `ChaCha20Rng::from_os_rng()` | `Random::new_secure()` (`crypto`) |

You do not have to change every call at once: `Random` implements rand's
`TryRng` and `SeedableRng`, so it can be passed to code that takes those
traits. `try_fill_bytes` needs rand's `TryRng` trait in scope. `uint` takes
an inclusive upper bound, hence `n - 1`.

## From an older vrd

The site you may have read before described vrd 0.0.6, built around the
Mersenne Twister. Versions 0.0.10 to 0.0.15 changed that:

- `Random::new()` is Xoshiro256++, not the Mersenne Twister. Use
  `Random::new_mersenne_twister()` to keep MT19937.
- `int`, `uint` and `random_range` are unbiased, so they return different
  values for the same seed than before 0.0.10.
- `normal()` uses the Ziggurat method since 0.0.11, which also changes its
  output for a seed.
- The generic `fill()` method is gone: use `try_fill_bytes` from rand's
  `TryRng`, or build values from `rand()` and `u64()`.
- The `logging` feature and the serde_json, YAML and TOML helpers are gone;
  use `serde` directly with the `serde` feature.
- `Random` no longer derives `Eq`, `Hash`, `Ord` or `PartialOrd`.
- Since 0.0.15, vrd needs Rust 1.89 or newer (it declared 1.70 before).

The [CHANGELOG](https://github.com/sebastienrousseau/vrd/blob/main/CHANGELOG.md)
lists every change, release by release.
