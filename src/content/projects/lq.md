---
title: "lq"
date: 2026-11-05
summary: "Shopify Theme Check and the Prettier Liquid plugin, ported to Rust. 60-80x faster, no Node."
tags: ["rust", "cli", "shopify"]
url: "https://rhgrieve.github.io/lq/"
repo: "https://github.com/rhgrieve/lq"
status: active
---

A native port of `shopify theme check` and the Liquid Prettier plugin. It's one binary with no runtime, and it never touches the network.

On Shopify's Horizon theme, `lq check` runs in 0.054s where `shopify theme check` takes 3.4s, and `lq fmt --check` runs in 0.025s where Prettier takes 2.0s. Its JSON output matches upstream byte for byte, so it drops into existing tooling. Embedded CSS and JS are formatted with Biome.

Releases ship as an npm tarball with binaries for macOS, Linux and Windows. You can also [try it in the browser](https://rhgrieve.github.io/lq/).

Not affiliated with Shopify. Source on [GitHub](https://github.com/rhgrieve/lq).
