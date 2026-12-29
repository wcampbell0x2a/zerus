# Download Crates

Use `zerus mirror` to download the `.crate` files for the dependencies of your projects.
```console
$ zerus mirror new-mirror ../deku/Cargo.toml ../adsb_deku/Cargo.toml
```

To mirror a crate by name, use `--crate`. A name alone gives the latest version, and
`name@version` gives that version. `--crate` implies `--get-feature-gated`.
```console
$ zerus mirror new-mirror --crate reqwest --crate serde@1.0.210
```

## All dependencies, for all features

Use `--get-feature-gated` to download all the dependencies of each crate, recursively,
for all features. The mirror then has the crates that your projects need if you enable
more features later.
```console
$ zerus mirror new-mirror --get-feature-gated ../deku/Cargo.toml
```

> [!NOTE]
> This expansion includes the dev and build dependencies of each crate, and ignores
> feature gates. Thus the result is much larger than what `cargo metadata` resolves. Even
> a small crate such as `cfg-if` expands to thousands of crates. To mirror only the
> resolved dependencies of a project, give its `Cargo.toml` and do not use `--crate`.

## The standard library

To build with `-Z build-std` offline, you also need the dependencies of the standard
library. Give the nightly toolchain to `--build-std`:
```console
$ zerus mirror new-mirror --build-std nightly-2024-10-09
```

If the toolchain does not have the `rust-src` component, zerus installs it with `rustup`.
zerus also copies a `Cargo.lock` file into the `rust-src` directory of the toolchain.

## The crates.io git index

Use `--git-index` to clone the full crates.io index into `new-mirror/crates.io-index`. If
the clone exists, zerus updates it. Use `--git-index-url` to write the server address to
the `config.json` of the index.
```console
$ zerus mirror new-mirror --git-index --git-index-url http://[IP]:8080 Cargo.toml
```

The index lists all the crates on crates.io, but the server can give only the crates that
are in the mirror. For an index of only those crates, [generate the index](./update-index.md).

## The top crates

To add the top 100 crates of the Rust Playground:
```console
$ git clone https://github.com/rust-lang/rust-playground
$ zerus mirror new-mirror rust-playground/top-crates/Cargo.toml
```

## Debug log

To log each download, add `--verbose` to any zerus command. If `RUST_LOG` is set, zerus
uses it and ignores `--verbose`.
