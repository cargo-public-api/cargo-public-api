# `public-api` changelog

## v0.53.1
* Make `PublicApi::assert_eq_or_update()` failures clearer with better labels and intuitive diff order (by bumping `snapshot-testing` to v0.1.9).

## v0.53.0
* Sort trait object bounds so rendering does not change between nightly toolchains. The principal trait comes first, then auto traits in alphabetical order, e.g. `dyn Foo + Send + Sync`.

## v0.52.2
* Bump `MINIMUM_NIGHTLY_RUST_VERSION` from incorrect `nightly-2025-08-02` to correct `nightly-2025-11-22`.

## v0.52.1
* Re-export `rustdoc-types` under the feature `experimental-feature-that-can-be-removed-in-a-patch-release_re-export-rustdoc-types`.

## v0.52.0
* Stop including function parameter names by default in the output. This avoids issues where renaming parameters shows up as API diffs.  This is especially relevant for trait impls, where fn parameter names are often `_`-prefixed.

  To opt-in to the old behavior of including parameter names, use the new `public_api::Builder::include_function_parameter_names(true)` method.
* Make renamed lib targets with `crate-type = ["rlib"]` work

## v0.51.0
* Also include default trait methods in impls, even if not overridden, just like in rustdoc HTML.

## v0.50.3
* Sort rendered attributes so rendering is determinstic and does not change with rustdoc JSON changes.

## v0.50.2
* Bump deps (to stop using deprecated `assert_cmd::Command::cargo_bin()` in tests).

## v0.50.1
* Add a new method `PublicApi::assert_eq_or_update(&self, snapshot_path: impl AsRef<Path>)` to enable convenient snapshot testing of the public API. Uses the same excellent diffing engine that `insta` is using. You can-opt out from the new `[dependencies]` by disabling the `"snapshot-testing"` feature that is enabled by default. See https://github.com/cargo-public-api/cargo-public-api/pull/818 for more info.

## v0.50.0
* Support `nightly-2025-08-02` and later.

## v0.49.0
* Support `nightly-2025-07-17` and later.

## v0.48.0
* Support `nightly-2025-06-22` and later.

## v0.47.1
* Bump deps.

## v0.47.0
* Support `nightly-2025-03-24` and later.
* Restore old and correct `#[repr(...)]` rendering

## v0.46.0
* Placeholder (not released at the moment).

## v0.45.0
* Placeholder (not released at the moment).

## v0.44.2
* Support `nightly-2025-02-26` and later but use a quick-hack where `#[repr(...)]` is rendered as e.g. `#[attr="Repr([ReprInt(UnsignedInt(U8))])")]`.

## v0.44.1
* Support precise capturing syntax in function return types: `-> impl Sized + use<'a, T>`

## v0.44.0
* Do not render function arg names `""` (`nightly-2025-02-05` and later)

## v0.43.0
* Support `nightly-2025-01-25` and later.

## v0.42.0
* Render `_` argument names in function declarations
* Add `PublicItem::id(&self) -> rustdoc_types::Id` and `PublicItem::parent_id(&self) -> core::option::Option<rustdoc_types::Id>`

## v0.41.0
* Render `?` in front of `core::marker::Sized` if applicable.

## v0.40.0
* Support `nightly-2024-10-18` and later.

## v0.39.0
* Support `nightly-2024-10-13` and later.

## v0.38.0
* Support `nightly-2024-09-10` and later.

## v0.37.0
* Move project from https://github.com/Enselic/cargo-public-api to https://github.com/cargo-public-api/cargo-public-api

## v0.36.0
* Render `pub const` types in more cases, such as for arrays and tuples.

## v0.35.1
* Don't panic when encountering constants without a type (e.g. `TakesConstGenericArg<120>`)

## v0.35.0
* Support `nightly-2024-06-07` and later.

## v0.33.1
* Fixup 'Avoid textual API diff when changing a trait impl to an auto-derived impl.'

## v0.33.0
* Avoid textual API diff when changing a trait impl to an auto-derived impl.

## v0.32.0
* Support `nightly-2023-08-25` and later
* Remove all deprecated API

## v0.31.0
* Change rendering of `impl` items to include generic args of the implementor
* Ignore `!` when sorting `impl`s to make `Send` and `Sync` order stable

## v0.30.0
* Support `nightly-2023-05-24` and later

## v0.29.1
* Prevent infinite RAM usage by hardening recursion detection

## v0.29.0
* Remove the `public-api` bin. Use `cargo public-api` instead.

## v0.28.0
* Rename `MINIMUM_NIGHTLY_VERSION` to `MINIMUM_NIGHTLY_RUST_VERSION` for clarity
* Deprecate `PublicApi::from_rustdoc_json()`. Use `public_api::Builder::from_rustdoc_json()` instead.
* Deprecate `Options`. Use `public_api::Builder` methods instead.

## v0.27.3
* Bump deps

## v0.27.2
* Bump deps

## v0.27.1
* Deprecate `PublicApi::from_rustdoc_json_str()`

## v0.27.0
* Make `Eq` and `Hash` for `PublicItem` only take tokens into account, to make diffing insensitive to internal data that has no bearing on public API surface of a crate
* Remove `Ord` and `PartialOrd` impls of `PublicItem` and `ChangedPublicItem`. Use `PublicItem::grouping_cmp` and `ChangedPublicItem::grouping_cmp` instead.
* Rename `MINIMUM_RUSTDOC_JSON_VERSION` to `MINIMUM_NIGHTLY_VERSION` for clarity

## v0.26.0
* Put auto-derived impls (`Clone`, `Debug`, etc) in a separate group, right after normal `impl`s
* Remove deprecated `Options::with_blanket_implementations`
* Split `Options::simplified` into `Options::omit_auto_trait_impls` and `Options::omit_blanket_impls`

## v0.25.0
* Get rid of `enum variant` and `struct field` prefixes in rendered items
* Group impl blocks together with their respective functions
* Bump all deps

## v0.24.1
* Make `PublicApi` implement `Display` to get `.to_string()`. All items in one big multi-line `String`.

## v0.22.0
* Remove deprecated `fn public_api_from_rustdoc_json_str()`

## v0.21.0
* Rename `PublicItemsDiff` to `PublicApiDiff`
* Make `PublicApiDiff::between(...)` take `PublicApi`s instead of `Vec<PublicItem>`s
* Hide `PublicApi::items` behind `PublicApi::items()` iterator
* Add `PublicApi::from_rustdoc_json(...)` that takes a rustdoc JSON file `Path`

## v0.20.1
* Allow to specify `--target-dir` when building rustdoc JSON

## v0.20.0
* deprecate `public_api_from_rustdoc_json_str` and replace with method on `PublicApi`
* move `rustdoc_json::build` into a struct fn `BuildOptions::build`

## v0.15.0
* Introduce `PublicApi` struct

## v0.12.4
* Add `PublicItemsDiff::is_empty()`

## v0.12.0
* Add `Token::Annotation`

## v0.11.5
* impl `Hash` for `PublicItem`

## v0.10.0
* Remove `TokenStream`

## v0.9.0
* Rename project from `public_items` to `public-api` and add `Token`s
