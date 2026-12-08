---
name: "vrd"
short_name: "vrd"
title: "Privacy: what vrdlib.com collects | vrd"
description: "What happens to your data on vrdlib.com: hosting on Cloudflare, the contact form, and the theme preference stored in your browser."
keywords: "vrd privacy, vrdlib.com privacy policy"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Privacy"
headline: "What this site collects"
lead: "Very little, and nothing that identifies you unless you send a message."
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
## What does the site itself store?

Only your choice of light, dark or system theme, saved in your browser's
local storage so the next page uses it. The site sets no cookies and runs no
analytics.

## Who hosts it?

The site is served by Cloudflare, which processes the technical data any
web request carries, such as your IP address, under Cloudflare's own
privacy policy. The vrd logo is loaded from cloudcdn.pro, the maintainer's
image host, which Cloudflare also serves.

## What happens to a message I send?

The contact form posts to Formspree, which delivers it by email. Your name,
email address and message are used only to reply to you.

## Does vrd send data anywhere?

No. vrd is a library that runs inside your program and makes no network
calls. To seed `Random::new()`, it asks the operating system for random bytes.
