---
name: "vrd"
short_name: "vrd"
title: "Getting started with vrd: add it, draw a number | vrd"
description: "Add vrd to a Rust project, draw integers, floats and choices, seed it for a reproducible sequence, pick a backend, and build it for no_std."
keywords: "vrd getting started, cargo add vrd, Rust random number example, seeded rng Rust"
author: "Sebastien Rousseau"
date: "2026-10-26"
news_publication_date: "2026-10-26"
layout: "page"
language: "en-GB"
schema: "page"
changefreq: "monthly"
eyebrow: "Getting started"
headline: "Your first random numbers"
lead: "From an empty Rust project to seeded, reproducible random numbers in one file."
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
## What do I need?

Rust 1.89 or newer, the minimum vrd's manifest declares since 0.0.15.

## How do I add it?

```bash
cargo add vrd
```

or in `Cargo.toml`:

```toml
[dependencies]
vrd = "0.0.15"
```

0.0.15 is the latest release on crates.io. The default feature is `std`,
which turns on `alloc`.

## How do I draw numbers?

```rust
use vrd::Random;

fn main() {
    let mut rng = Random::new();           // Xoshiro256++, seeded by the OS

    println!("u32:        {}", rng.rand());
    println!("u64:        {}", rng.u64());
    println!("[1, 100]:   {}", rng.int(1, 100));
    println!("[0.0, 1.0): {}", rng.float());
    println!("choice:     {:?}", rng.choose(&[10, 20, 30]));
}
```

`Random::new()` asks the operating system for a seed and may panic if none is
available; `Random::from_seed` never does.

## How do I get the same numbers every run?

Seed the generator yourself:

```rust
use vrd::Random;

let mut rng = Random::from_u64_seed(0xCAFE_BABE);
let first = rng.rand(); // 2783027749 with vrd 0.0.15
```

`Random::from_seed([u8; 32])` takes a 32-byte seed instead. Neither
allocates.

## How do I use another backend?

Call its constructor; the methods stay the same.

```rust
use vrd::Random;

let mut mt = Random::new_mersenne_twister(); // MT19937
let mut pcg = Random::new_pcg32();           // needs the pcg feature
let mut secure = Random::new_secure();       // ChaCha20, needs the crypto feature
let token = secure.base64_token(32);
```

```toml
[dependencies]
vrd = { version = "0.0.15", features = ["pcg", "crypto"] }
```

## How do I build for an embedded target?

Turn off the default features and seed manually:

```toml
[dependencies]
vrd = { version = "0.0.15", default-features = false }
```

```rust
use vrd::Random;

let mut rng = Random::from_seed([0x42u8; 32]);
let n = rng.rand();
```

## Where next?

- The [API guide](https://docs.vrdlib.com/vrd/index.html) for every method and Cargo feature.
- The [migration guide](/migration/) if you are coming from `rand`,
  `fastrand` or an older vrd.
- The full API reference on [docs.rs](https://docs.rs/vrd).
