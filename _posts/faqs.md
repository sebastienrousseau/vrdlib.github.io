---
name: "vrd"
short_name: "vrd"
title: "Frequently asked questions about vrd | vrd"
description: "Answers about vrd: cryptographic security, the Mersenne Twister, the Rust version, reproducible runs, threads, no_std, output stability and versions."
keywords: "vrd faq, is vrd secure, vrd mersenne twister, vrd msrv, vrd no_std"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "FAQ"
headline: "Frequently asked questions"
lead: "Short answers first; each links to the page with the detail where there is one."
nav_faqs: "true"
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
## What is vrd?

vrd is a free, open-source random number generator library for Rust. It uses Xoshiro256++ by default and adds Mersenne Twister, PCG, ChaCha20 and quasi-random sequences behind Cargo features. See the [features](/features/).

## Is vrd cryptographically secure?

Only with the `crypto` feature and `Random::new_secure()`, which uses ChaCha20. The default Xoshiro256++ generator, the Mersenne Twister and PCG are predictable and must not be used for secrets. See the [security page](/security/).

## Does vrd still use the Mersenne Twister?

Not by default. Since 0.0.10, `Random::new()` uses Xoshiro256++. The Mersenne Twister is still available through `Random::new_mersenne_twister()` for code that needs MT19937's exact output. See the [migration guide](/migration/).

## Which Rust version do I need?

Rust 1.89 or newer, the minimum vrd's manifest declares since 0.0.15.

## Can I get the same numbers on every run?

Yes. Seed the generator with `Random::from_u64_seed` or `Random::from_seed` and it produces the same sequence every time. See [reproducible sequences](/features/#reproducible-sequences).

## Can I share one generator between threads?

No. A Random holds mutable state. Use one per thread, each with its own seed, or `split()` streams from the default backend.

## Does it work without the standard library?

Yes. With default features off, the core builds without std or an allocator; CI checks it for a Cortex-M target and for WebAssembly. Seed it yourself there.

## Is the output stable between versions?

The project aims to keep the output for a seed the same between patch releases and lists any change by method in the CHANGELOG. Releases 0.0.10 and 0.0.11 changed the output of int, uint, random_range and normal.

## Why are 0.0.13 and 0.0.14 not on crates.io?

They updated dependencies only and were not published. 0.0.15, on crates.io since 1 December 2026, carries those updates and has the same API as 0.0.12.

## What does it cost, and under which licence?

Nothing. vrd is free software under the Apache License 2.0 or the MIT licence, at your option.

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is vrd?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "vrd is a free, open-source random number generator library for Rust. It uses Xoshiro256++ by default and adds Mersenne Twister, PCG, ChaCha20 and quasi-random sequences behind Cargo features."
      }
    },
    {
      "@type": "Question",
      "name": "Is vrd cryptographically secure?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Only with the crypto feature and Random::new_secure(), which uses ChaCha20. The default Xoshiro256++ generator, the Mersenne Twister and PCG are predictable and must not be used for secrets."
      }
    },
    {
      "@type": "Question",
      "name": "Does vrd still use the Mersenne Twister?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Not by default. Since 0.0.10, Random::new() uses Xoshiro256++. The Mersenne Twister is still available through Random::new_mersenne_twister() for code that needs MT19937's exact output."
      }
    },
    {
      "@type": "Question",
      "name": "Which Rust version do I need?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Rust 1.89 or newer, the minimum vrd's manifest declares since 0.0.15."
      }
    },
    {
      "@type": "Question",
      "name": "Can I get the same numbers on every run?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Seed the generator with Random::from_u64_seed or Random::from_seed and it produces the same sequence every time."
      }
    },
    {
      "@type": "Question",
      "name": "Can I share one generator between threads?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. A Random holds mutable state. Use one per thread, each with its own seed, or split() streams from the default backend."
      }
    },
    {
      "@type": "Question",
      "name": "Does it work without the standard library?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. With default features off, the core builds without std or an allocator; CI checks it for a Cortex-M target and for WebAssembly. Seed it yourself there."
      }
    },
    {
      "@type": "Question",
      "name": "Is the output stable between versions?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The project aims to keep the output for a seed the same between patch releases and lists any change by method in the CHANGELOG. Releases 0.0.10 and 0.0.11 changed the output of int, uint, random_range and normal."
      }
    },
    {
      "@type": "Question",
      "name": "Why are 0.0.13 and 0.0.14 not on crates.io?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "They updated dependencies only and were not published. 0.0.15, on crates.io since 1 December 2026, carries those updates and has the same API as 0.0.12."
      }
    },
    {
      "@type": "Question",
      "name": "What does it cost, and under which licence?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Nothing. vrd is free software under the Apache License 2.0 or the MIT licence, at your option."
      }
    }
  ]
}
</script>
