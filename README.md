# Mori Computer Use

The MCP server that lets an agent application see and use the Mori desktop, once the person in front of the screen allows it. It speaks MCP over stdio and drives the compositor's `cutefish_computer_control_v1` and `ext_image_copy_capture` interfaces; the compositor asks for consent, keeps the agent visible, and stops it the moment the pointer or the keyboard is touched.

## Status

Nothing from this repository has been released: no package, no APT repository, no signing
key. No Mori workflow builds or tests it either — the shared recipe in
[`Morii-OS/.github`](https://github.com/Morii-OS/.github) drives CMake/Ninja projects and this
is a Cargo one — so the command below is the only documented way to build it, and no statement
that this server passes tests should be read as verified until its own workflow exists.

## Dependencies

Rust (edition 2021) and the crates in `Cargo.toml`. `.cargo/config.toml`
builds offline against the Debian packages:

```shell
sudo apt install rustc cargo librust-wayland-client-dev librust-wayland-scanner-dev \
  librust-wayland-protocols-dev librust-wayland-backend-dev librust-serde-json-dev \
  librust-png-dev librust-jpeg-encoder-dev librust-base64-dev librust-bitflags-dev \
  librust-libc-dev librust-memmap2-dev
```

## Build

```shell
cargo build --release
```

## Install

```shell
sudo install -m 755 target/release/cutefish-computer-use /usr/bin/
```

The compositor only trusts the server at `/usr/bin/cutefish-computer-use`.

## Use

Add it to an agent app as a stdio MCP server, for example:

```shell
claude mcp add cutefish -- /usr/bin/cutefish-computer-use
```

## License

BSD-3-Clause; see [LICENSE](LICENSE).

## Part of Mori OS

Mori OS is a personal Linux distribution for people at home on a Mac. Its desktop
is derived from the [Cutefish](https://github.com/cutefishos) desktop, and this
repository is Mori's copy of
[`cutefishos/cutefish-computer-use`](https://github.com/cutefishos/cutefish-computer-use).

**Naming.** The Wayland interfaces it drives are the compositor's wire contract, and the crate names follow Rust convention. What a user consents to is the Mori desktop.

**Contributing.** Changes to this repository follow the organisation's rules in
[`CONTRIBUTING.md`](https://github.com/Morii-OS/.github/blob/main/CONTRIBUTING.md), and
[`SUPPORT.md`](https://github.com/Morii-OS/.github/blob/main/SUPPORT.md) says where to ask.

**Provenance.** No commit was rewritten and no licence header was changed during
the migration, so `git log` and `git blame` in this repository still name the
original authors. The licence terms of each component and the record of what Mori
is built on live in
[`mori-os`](https://github.com/Morii-OS/mori-os) — see
[docs/architecture.md](https://github.com/Morii-OS/mori-os/blob/main/docs/architecture.md)
for how the pieces fit.

**Build.** No Mori workflow builds this repository yet. The shared recipe in
[`Morii-OS/.github`](https://github.com/Morii-OS/.github) drives CMake/Ninja projects and
this is a Cargo one, so it is not covered - and nothing here should be read as tested until
its own workflow exists.
