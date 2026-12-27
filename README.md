# Joel D'Souza

**Identity and authorization for AI agents, in Rust.** Founder of [**/dev/random**](https://github.com/devrandom-labs) · CTO at Trive · relocating Oslo → New York

**41 crates on [crates.io](https://crates.io/users/joeldsouzax) · 107k+ downloads** · KERI/CESR, actor runtimes, event sourcing: `no_std`, WASM, post-quantum ready

---

### What I'm building

**Agency**: agents act for people and businesses, and the people stay in control. You know who an agent represents, decide what it may do, and can see what happened.

| Project | What it is |
| --- | --- |
| **[Selo](https://github.com/devrandom-labs/selo)** | Edge-custody KERI identity. Keys live on phones, desktops, browsers and agent runtimes; no always-on cloud agent per user. Multi-role node (Witness, Registrar, Relay, Router, Watcher) with post-quantum pre-rotation (BLAKE3-512 → ML-DSA-65, X-Wing). |
| **[CESR / KERI](https://github.com/devrandom-labs/cesr)** | Sans-IO KERI core plus CESR encoding: 5 crates, `no_std` and WASM, fuzzed. [`cesr-rs`](https://crates.io/crates/cesr-rs) · [`keri-rs`](https://crates.io/crates/keri-rs) |
| **[Bombay](https://github.com/devrandom-labs/bombay)** | Statically typed actor runtime over a mutual-TLS Zenoh mesh, where actors are addressed by cryptographic identity, not host:port. [`bombay-rs`](https://crates.io/crates/bombay-rs) · [`bombay-behavior`](https://crates.io/crates/bombay-behavior) |
| **[Mnesis](https://github.com/devrandom-labs/mnesis)** | Event sourcing and CQRS kernel with no `Box<dyn>` and no hidden allocations. Compiles to bare-metal ARM and WASM; benchmarked on CodSpeed. [`mnesis`](https://crates.io/crates/mnesis) |

**Varde** (runtime.nyc builder week): cryptographic spending permits and an offline kill switch for autonomous agents.

### Elsewhere

- **CTO, Trive**: rebuilt and relaunched a 5-app marketplace for 20,000+ users (event-sourced NestJS + Effect-TS, Stripe Connect, GCP), shipped with an adversarial 6-agent AI engineering harness
- **Winner, Best Supabase Use Case**: The New Agentic Economy Hackathon, NYC, Oct 2026 ([Breadcast](https://github.com/joeldsouzax/vast-hackathon))
- 15 years in software: fintech, payments, crypto trading, and leading a 36-engineer org

[LinkedIn](https://linkedin.com/in/joeldsouzax) · [crates.io](https://crates.io/users/joeldsouzax) · [/dev/random](https://github.com/devrandom-labs)
