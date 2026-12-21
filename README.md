# Fix Forward · processors-rs 0.7.1

Temporary compatibility patch for users of EmbedAnything 0.7.1. This repository is independent of [upstream](https://github.com/StarlightSearch/EmbedAnything). Package name and version are unchanged. The `ff.1` tag identifies the initial patch.

Upgrade pdf-extract from 0.9 to 0.12.1 to use lopdf 0.42. This is a manifest-only change.

## Use both patches at the workspace root

Merge these entries into the existing patch table if you have one. Cargo applies overrides from the root of the consuming workspace. A library's own overrides do not follow it into your application.

```toml
[patch.crates-io]
docx-rust = { git = "https://github.com/slablabai/ff-docx-rust.git", rev = "fbf18356063beaaa6ff3f3e05f894f45a49f4c49" }
processors-rs = { git = "https://github.com/slablabai/ff-processors-rs.git", rev = "f6e0c7cd9e002bce62e5ec80626018842ed65e89" }
```

Refresh the lockfile with `cargo update -p processors-rs@0.7.1 -p docx-rust@0.1.8`. Review the lock diff and check the reader paths with `cargo tree --locked`, enabling your application's embedding features. Run your own tests and advisory checks. Other dependencies may bring in separate versions of zip or lopdf. This source snapshot carries no compatibility guarantee.

## Provenance and removal

* [Original crate](https://crates.io/crates/processors-rs/0.7.1) SHA-256 `dd72b7301185a06eaad06906c2ec670db4693927b9dc0083178659b0d076f4eb`
* [Patch against the imported library](https://github.com/slablabai/ff-processors-rs/commit/f6e0c7cd9e002bce62e5ec80626018842ed65e89) · [license](LICENSE)
* The import keeps the library source, upstream README and Cargo's normalized manifest from `[package]` onward. The Apache 2.0 license is from [the recorded upstream commit](https://github.com/StarlightSearch/EmbedAnything/blob/ccf42f2d24b7abd0c54cce4d7ffe3d5021d848ce/LICENSE).

When published versions allow the newer readers, remove each corresponding patch, resolve again, and repeat the graph, advisory and test checks. Keep the previous lockfile and manifest together for rollback.

---

## Upstream README

# Processors

This crate contains various "processors" that accept files/folders/bytes and produced a chunked, metadata-rich document
description. This is especially helpful for retrieval-augmented generation!
