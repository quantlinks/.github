# quantlinks

**Post-quantum peer-to-peer networking, from 10 Gbps fiber to 5 bps radio.**

quantlinks builds a cross-platform Rust stack that unifies encrypted chat, file
transfer, decentralized web hosting, private and group VPNs, sandboxed plugins,
and voice/video over one shared post-quantum identity, capability, and content
model.

## What we're building

- **[quantlinks](https://github.com/quantlinks/quantlinks)** — the core
  architecture and Cargo workspace: sans-io protocol cores, adaptive QUIC and
  TUN I/O, constrained-link parcel routing, capability-based authorization, and
  a privileged management daemon.

## Principles

- **Post-quantum by default** — strict CNSA 2.0 primitives with versioned,
  migratable suites and no classical-only wire fallback.
- **One system across envelopes** — the same identity, authorization, and
  content semantics on a fiber link and on a duty-cycled LoRa link.
- **No silent downgrade** — routing profile, envelope, and cryptographic policy
  are explicit, pinned in the session, and visible to the user.
- **Wire cost is a first-class contract** — features declare their per-envelope
  byte budgets, and constrained-path concerns never tax the fast path.

## Status

Design and architecture stage. Implementation repositories will appear here as
crates are published.
