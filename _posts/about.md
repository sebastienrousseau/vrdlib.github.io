---
name: "vrd"
short_name: "vrd"
title: "About vrd and its author, Sebastien Rousseau | vrd"
description: "Who builds vrd, and its facts: the crate, licence, Rust version, latest release, versioning policy, and where its source and security policy live."
keywords: "vrd author, sebastien rousseau, vrd licence, vrd versions"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "About"
headline: "About vrd"
lead: "vrd is an open-source project by Sebastien Rousseau and its contributors."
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
## Who builds vrd?

vrd is written by [Sebastien Rousseau](https://sebastienrousseau.com/) and
its contributors, credited as "The vrd Contributors". He is on
[GitHub](https://github.com/sebastienrousseau) as sebastienrousseau. Version
0.0.1 was published on crates.io in February 2023, and version 0.0.10 in
April 2026 replaced the Mersenne Twister default with Xoshiro256++.

## Project facts

| | |
| :--- | :--- |
| **Crate** | `vrd` on crates.io, with a small `vrd` command |
| **Language** | Rust, 2021 edition |
| **Rust version** | 1.89 or newer, declared in the manifest since 0.0.15 |
| **Licence** | Apache-2.0 or MIT, at your option |
| **Latest release on crates.io** | [0.0.15](https://crates.io/crates/vrd/0.0.15), 1 December 2026 |
| **Latest tag** | [v0.0.15](https://github.com/sebastienrousseau/vrd/releases/tag/v0.0.15), 1 December 2026, signed |
| **Source** | [github.com/sebastienrousseau/vrd](https://github.com/sebastienrousseau/vrd) |
| **API reference** | [docs.rs/vrd](https://docs.rs/vrd) |
| **Security policy** | [SECURITY.md](https://github.com/sebastienrousseau/vrd/security/policy) |

## How is it versioned?

vrd is pre-1.0 and follows Semantic Versioning. Its
[policies](https://github.com/sebastienrousseau/vrd/blob/main/doc/POLICIES.md)
aim to keep the output for a given seed the same between patch releases and to
name any method whose output changes in the CHANGELOG. While the version is
0.0.x, read every release's notes before upgrading: 0.0.10 and 0.0.11 both
changed outputs.
