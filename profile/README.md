<p align="center">
  <a href="https://moq.rs"><img src="https://raw.githubusercontent.com/moq-rs/moq-rs.github.io/master/res/moq-rs-mark.png" alt="moq.rs" height="140"></a>
</p>

<h1 align="center">Media over QUIC in Rust</h1>

<p align="center">
  <a href="https://moq.rs">🌐 Website</a>
  ·
  <a href="https://docs.rs/moqt">📖 Docs</a>
  ·
  <a href="https://github.com/moq-rs/moq/tree/master/moqx#readme">🎬 MoQ X Apps</a>
  ·
  <a href="https://github.com/moq-rs/moq/blob/master/docs/conformance.md">✅ Conformance</a>
</p>

---

We build [Media over QUIC Transport](https://datatracker.ietf.org/doc/draft-ietf-moq-transport/) (MOQT) in Rust: the IETF's protocol to publish and subscribe to live media over QUIC and WebTransport. Run the clients and servers in **MoQ X Apps**, or build your own with our Rust libraries. Everything is dual-licensed MIT / Apache-2.0.

Our cores are **Sans-I/O**: pure state machines with no sockets, no tasks, and no clock of their own. Bytes and the time go in, bytes and events come out. So a test can let an hour pass at once and repeat exactly what happened, and the async layer is not tied to one runtime or one QUIC library.

## Crates

| Crate | | What it is | |
| --- | --- | --- | --- |
| [**moqx**](https://github.com/moq-rs/moq/tree/master/moqx#readme) | [![crates.io](https://img.shields.io/crates/v/moqx.svg)](https://crates.io/crates/moqx) | **MoQ X Apps.** Command-line applications and shared utilities | [docs](https://docs.rs/moqx) |
| [**moqt**](https://github.com/moq-rs/moq/tree/master/moqt#readme) | [![crates.io](https://img.shields.io/crates/v/moqt.svg)](https://crates.io/crates/moqt) | **For applications.** The async layer of MoQ Transport: sessions over QUIC and WebTransport, for clients and servers | [docs](https://docs.rs/moqt) |
| [**moqr**](https://github.com/moq-rs/moq/tree/master/moqr#readme) | [![crates.io](https://img.shields.io/crates/v/moqr.svg)](https://crates.io/crates/moqr) | **For relays.** Routing, forwarder and cache, Sans-I/O | [docs](https://docs.rs/moqr) |
| [**moqp**](https://github.com/moq-rs/moq/tree/master/moqp#readme) | [![crates.io](https://img.shields.io/crates/v/moqp.svg)](https://crates.io/crates/moqp) | **The protocol.** Types, codec and session, Sans-I/O | [docs](https://docs.rs/moqp) |

[MoQ X Apps](https://github.com/moq-rs/moq/tree/master/moqx#readme) includes a date server, a text client, a [chat client](https://github.com/moq-rs/moq/tree/master/moqx#the-chat), a relay and an [interop client](https://github.com/moq-rs/moq/tree/master/moqx#interop-client) for testing relays.

```text
                      MoQ X Apps
           publishers, subscribers, relays
               +<------- moqx ------->+
               |           |          |
               v           |          v
             moqt          |        moqr
               |           |          |
               |           v          |
               +-------> moqp <-------+
               |
               v
   runtime: tokio, smol, or your own
   transport: QUIC or WebTransport on quinn or quiche, or your own
```

From the root of [moq](https://github.com/moq-rs/moq), build all five apps with `cargo build -p moqx --bins` or install them locally with `cargo install --path moqx`.

To build your own application, start with the async library.

```bash
cargo add moqt
```

## What works

* **Drafts 18 and 22** of `draft-ietf-moq-transport`, behind one interface. Both sides agree on one when they connect.
* **QUIC and WebTransport**, on the same port of a server.
* **A relay with a cache**, between peers at different drafts and on different transports.
* **Interop tests** against Google's [QUICHE](https://github.com/google/quiche) and Meta's [moxygen](https://github.com/facebookexperimental/moxygen), for every pull request.

<p>
  <a href="https://github.com/moq-rs/moq/actions/workflows/cargo.yml"><img src="https://github.com/moq-rs/moq/actions/workflows/cargo.yml/badge.svg?branch=master" alt="cargo"></a>
  <a href="https://github.com/moq-rs/moq/actions/workflows/interop.yml"><img src="https://github.com/moq-rs/moq/actions/workflows/interop.yml/badge.svg?branch=master" alt="interop"></a>
  <a href="https://codecov.io/gh/moq-rs/moq"><img src="https://codecov.io/gh/moq-rs/moq/graph/badge.svg" alt="Code coverage"></a>
</p>

This is an early version. Our interfaces may still change, and so may the drafts.

## Test against our relay

`relay.moq.rs` is an open relay for interop tests, at drafts 22 and 18. It needs no account, and its certificate is from a public authority.

| Transport | URL |
| --- | --- |
| QUIC | `moqt://relay.moq.rs:443` |
| WebTransport | `https://relay.moq.rs:443` |

* **To subscribe**, take the track `date` in the namespace `moq-date`. It has an object each second.
* **To publish**, take any namespace, with something random in it.

With our own client, in a checkout of [moq](https://github.com/moq-rs/moq) on macOS, over QUIC:

```bash
cargo run -p moqx --bin moq_text_client -- --connect-url moqt://relay.moq.rs:443 --ca /etc/ssl/cert.pem
```

Over WebTransport:

```bash
cargo run -p moqx --bin moq_text_client -- --connect-url https://relay.moq.rs:443 --ca /etc/ssl/cert.pem
```

It is for tests only: everybody can see everything on it, its log keeps the addresses of clients, and it may restart at any time. [More about it](https://moq.rs/#public-relay).

## Work with us

[Issues](https://github.com/moq-rs/moq/issues) and pull requests are welcome: bug reports, interop with other implementations, performance, and what is [not there yet](https://github.com/moq-rs/moq#what-works). Sans-I/O means you can usually test your change without a network.
