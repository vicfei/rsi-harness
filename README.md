# RSI Harness

[![CI](https://github.com/vicfei/rsi-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/vicfei/rsi-harness/actions/workflows/ci.yml)

<p align="center"><img src="assets/banner.svg" alt="RSI Harness — recursive self-improvement, on a leash" width="880"></p>

**A runtime that improves itself — and can prove it. Every gain is
shadow-verified, evidence-chained, and reversible.**

RSI Harness lives on your chat channels (WeChat + the local WebChat console)
and runs for months without supervision: it sediments experience into
versioned skills, promotes them through shadow verification under tiered
authority, retunes its own model routing, and writes every change — to your
data or to itself — into a tamper-evident ledger:

![demo: flip one byte of a historical ledger entry — the runtime refuses to run](assets/demo-tamper.gif)

*(Real output: a live home, one `sed` command, one byte of history changed.)*

[中文版 README](README.zh-CN.md)

## Why it is different

Most agent frameworks optimize for the demo. RSI Harness optimizes for the
other 11 months: an agent that improves itself needs to do so under evidence
and control, not vibes — and it needs to survive its own modifications, a
plugin crashing at 3 a.m., or you simply wanting yesterday back. The
architecture is built around that, from the kernel up:

- **Recursive self-improvement is the product, not a roadmap slide.**
  Experience sediments into versioned, content-addressed skill assets;
  promotion to global scope requires shadow verification (candidate vs
  incumbent on real goals) and R-level authorization; a weekly GEPA loop
  clusters failures into promotion proposals; model routing self-tunes per
  task cluster. In production: a promoted skill cut real-traffic tokens
  **−69%**, a full GEPA cycle promoted a quota-failure fix through the R1
  gate, and three shadow wins downshifted a task cluster to the budget model
  with live savings on the dashboard.
- **Temporal composability — every change is reversible.** Any state change
  registers its inverse; the system can roll back to any historical point in
  LIFO order, including rolling back a rollback. Effects come in three
  auditable forms (register / perform / bracket), all journaled.
- **Spatial composability — declare, never wire.** Components declare
  dependencies and coeffects reactively; the runtime drives lifecycles.
  Shadow branches plug in without polluting the live system.
- **Confluence as a tested invariant.** Any sequence of plugin
  activation/deactivation converges to the same quiescent state as a
  one-shot dependency-ordered composition. This is not a hope — it is
  property-based tested, shrunk-counterexample-hardened.
- **RSI with a leash.** Exploration happens in COW branches; merging
  happens at gates. Privileges auto-lower and never auto-raise down the
  spawn chain — self-improvement cannot self-authorize.
- **A ledger, not a log.** An append-only, hash-chained ledger with
  Merkle-sealed segments, snapshots, and a SQLite projection that can be
  rebuilt from the log at any time. Crash recovery is fuzz-tested at
  1,000 iterations — torn writes, mid-append deaths, and tampering all
  recover or refuse loudly.
- **Capability security end to end.** Peers derive trust levels
  (owner / known / guest / untrusted); budgets, tool visibility
  (R0 read-only … R4 destructive), and event visibility are enforced from
  a single declarative table — a guest can use the agent without ever
  seeing a write-capability or another session's events.
- **Crash containment by construction.** External-source plugins execute in
  isolated worker subprocesses: a segfault, hang, or memory leak cannot take
  down the host; the call degrades, the worker is rebuilt, the task
  continues.
- **Real channels, real media.** Ships with a WeChat personal-bot channel
  (text, typing indicator, chunked replies, images with on-device decryption
  + CAS archiving + vision recognition, voice transcription) and a WebChat
  console — all routed through one session-serializing gateway.

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│ L3  Meta-improvement (RSI spark)                          │
│     reflector · optimizer · R-level gates · shadow verify │
├──────────────────────────────────────────────────────────┤
│ L2  Experience assets                                     │
│     skill library (version tree) · memory · curation      │
├──────────────────────────────────────────────────────────┤
│ L1  Execution                                             │
│     agent loop · trace recorder · parallel sessions       │
├──────────────────────────────────────────────────────────┤
│ L0.5 Access plane                                         │
│     channels · session routing · lane queues · trust      │
├──────────────────────────────────────────────────────────┤
│ L0  Composable kernel                                     │
│     Context · reversible effects · coeffects · ledger     │
└──────────────────────────────────────────────────────────┘
```

Key invariants enforced by the kernel (each backed by tests):

| # | Invariant |
|---|---|
| INV-1 | Confluence — arbitrary activation orders converge |
| INV-2 | Reversibility — rollback to any point, including rollbacks |
| INV-3 | Monotonic capability decay down the spawn chain |
| INV-4 | Single writer — shared state only via the serial ledger |
| INV-5 | Constitution unreachable at runtime |
| INV-6 | Mode ratchet — privileges auto-lower, never auto-raise |

## Companion project

**[dsh-super-agent](https://github.com/vicfei/dsh-super-agent)** — admission
control, observe mode & tickets for CLI coding agents (Claude Code, Codex, …).
Same author, same trust-first philosophy, a different surface: that one guards
coding agents at the gate; this one keeps a self-improving runtime trustworthy
over months of unattended evolution.

## The bargain

<p align="center"><img src="assets/bargain.svg" alt="Autonomy is exchanged, never given: every capability buys its matching control" width="880"></p>

## Lineage: DeepSeek Harness

The architectural DNA of this project — **spatiotemporal composability**
(reversible effects as the time axis, reactive coeffects as the space axis),
**everything-is-a-plugin**, every plugin inspectable and replaceable — comes
from the [Cordis](https://github.com/cordiverse/cordis) programming paradigm
([_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512)),
as pioneered in production by [**DeepSeek Harness** (`dsh`)](https://github.com/deepseek-ai/deepseek-harness),
the open-source agent harness by DeepSeek AI.

`RSI Harness` is an **independent Python-route descendant** of that
philosophy, applied to recursive self-improvement: no shared code with dsh
(TypeScript), not a fork, and not affiliated with DeepSeek or the
`deepseek-ai` organization. Where dsh is a general agent harness, RSI Harness
bets the same composability discipline on one scenario — a personal runtime
that improves itself for months on real traffic: remembering with
crypto-forgetting, scheduling, promoting its own skills, and anchoring its
safety rules in a tamper-evident ledger.

The first-class model adapter is DeepSeek (the project grew up debugging
reasoning-model discipline against `deepseek` APIs). The name states the bet
plainly: **recursive self-improvement, on a leash.**

## Status

| Milestone | Scope | Exit evidence |
|---|---|---|
| **M0 — composable kernel** ✅ | Context, effect triad, reactive coeffects, durable ledger, CAS, rollback | Confluence PBT 5/5; crash-recovery fuzz (1,000 iterations, zero inconsistencies); pyright strict; CI green |
| **M1 — it runs** ✅ | LLM adapters, agent loop, skill sedimentation/reuse, WebSocket gateway + WebChat, traces & replay bundles | End-to-end dialogue, skill reuse, non-empty replay bundles — all with real LLM traffic |
| **M2 — it connects** ✅ | WeChat channel (text/typing/media), trust-level degradation, worker isolation, hot plug/unplug | Real WeChat traffic (incl. image recognition & voice); trust matrix tested cell-by-cell; worker-crash penetration tests; bind→unbind→rebind without restart |
| **M3 — it forks** ✅ | Sub-agent spawner (authorization algebra: strictly-decreasing budgets, tool subsets, trust ratchet), COW session branches, write-capture overlay | Real deepseek parent task spawning two parallel sub-agents (interleaved traces in the ledger); algebra pinned by PBT; 100-session write-capture SLO within bound |
| **M4 — it evolves** ✅ | Promotion pipeline + shadow verification + R-gate, Curator, GEPA weekly loop, replay fidelity, model auto-routing, workflow compilation | Two real promoted skills on `main` (real shadow runs, −69% tokens on one); a full real GEPA cycle (quota failure → attribution → shadow tie → R1 promote); real routing downgrade (3 shadow wins → cluster downshift to the budget model, live savings dashboard); 50 real stable tasks → 9-node DAG compiled by deepseek → real execution with F.4 failure-degrade |
| **M5 — hands off** ✅ | Constitution layer (ledger-anchored, tamper ⇒ graceful shutdown), 30-day soak, security self-audit | Constitution anchored (sha `3b2efd0f…`) and re-verified daily; soak completed 30/30 days with **P0 = 0** (clock still running: 55+ days unattended); self-audit published in `docs/research/` |
| **Memory system (§6.5)** ✅ | Episodic + semantic layers, trust-gated writes, poison lint, per-item DEK / per-subject KEK crypto-forgetting, cross-session recall injection | Real traffic: a real task distilled into encrypted memories; next task recalled them (`memory.use` in the ledger); owner CLI decrypts; ledger & CAS blobs verified plaintext-free |
| **Scheduled jobs (Appendix C)** ✅ | Natural-language cron creation (one LLM compile), scheduler runtime, trust-snapshot revalidation (downgrade auto-pauses), misfire semantics, per-job rCeiling tool cap | Real traffic: “每天早上七点给我科技新闻摘要” compiled to `0 7 * * *` in one call; an every-minute job fired on schedule with real traces; daemon owns the ledger (CLI goes over loopback WS) |

The authoritative design baseline lives in [`docs/design/`](docs/design/)
(frozen, R3-graded; changes go through RFC). Research notes are in
[`docs/research/`](docs/research/).

## Quick start

Requires Python 3.12+.

```bash
git clone https://github.com/vicfei/rsi-harness.git
cd rsi-harness
python3 -m venv .venv && .venv/bin/pip install -e ".[dev]"

.venv/bin/pytest -q                    # full suite (unit + PBT + fuzz + channels)
.venv/bin/ruff check src tests         # lint
.venv/bin/pyright src                  # strict type check
```

Or install from PyPI:

```bash
pip install rsi-harness           # 0.3.0+ (the pre-0.3 line shipped under an earlier package name)
# or straight from git: pip install git+https://github.com/vicfei/rsi-harness.git
```

Running the daemon (gateway on loopback + WeChat channel) additionally needs a
credentials file at `~/.deepseek-bot/credentials/providers.json` (0600) — see
`src/deepseek_bot/llm.py` for the expected provider entries. (Existing
`~/.naga` homes keep working: the runtime falls back to them automatically.)

```bash
rsi-harness daemon start       # http://127.0.0.1:18789 — WebChat console
rsi-harness doctor             # self-check (the `deepseek-bot` CLI alias still works)
```

## Try it

Once the daemon is up:

1. **WebChat** — open <http://127.0.0.1:18789> and chat directly (loopback
   connection = owner trust).
2. **WeChat** — click **📱 绑定微信** on the same page, scan the QR code with
   WeChat, and the bot appears in your contact list — text, voice (auto-
   transcribed) and images work end-to-end. Binding is hot: no restart needed.

**Multiple people?** Yes — each person scans their own QR code and gets an
**independent bot identity** (the platform provisions one per binding), with
session, memory and trust isolated per user. Two concurrent real users have
been verified in production. Note the current posture is *personal /
small-circle deployment*: a fresh QR binding is granted **owner** trust on
your instance, and the WebChat console is loopback-only by design — see
`docs/design/` for the trust model before opening an instance to strangers.

![demo: doctor on the production daemon — ledger chain verified, constitution anchor matched](assets/demo-doctor.gif)

*(Every line is real output from the live production daemon — running
unattended since 2026-10-15.)*

## Architecture

<p align="center"><img src="assets/architecture.svg" alt="Channels → gateway lanes → agent loop with trust-gated tools → hash-chained ledger feeding CAS, projections and the constitution; evolution loops on the side" width="880"></p>

## Repository layout

```
src/deepseek_bot/
  kernel.py        # L0 seed kernel (frozen baseline twin; in-place evolution follows RFCs)
  ledger_store.py  # durable ledger: append log, Merkle seals, snapshots, CAS, SQLite projection
  gateway.py       # WebSocket gateway: lane queues, trust policy, event visibility matrix
  agent.py         # agent loop with tracing and skill sedimentation
  skills.py        # version-tree skill store (content-addressed)
  trust.py         # peer trust derivation (allowlist + channel defaults)
  worker.py        # subprocess isolation for external-source plugins
  wechat.py        # WeChat iLink channel: polling, typing, chunking, media, vision
  daemon.py cli.py # runtime host and CLI
docs/design/       # frozen design baseline (4 documents + spec-constants + checker)
docs/research/     # research notes and RFC material
tests/             # unit, property-based, crash-fuzz, channel and integration suites
```

The Python module remains `deepseek_bot` — kept stable so existing homes,
imports and the `deepseek-bot` CLI alias never break. The runtime identity
lives in the ledger, not the import path.
## Contributing

Issues and pull requests are written in **English** (the project's working
language for public artifacts; either language is fine in discussion).
Changes go through issue → branch → PR → CI (ruff / pyright strict /
pytest / freeze checker) → merge commit. The frozen design baseline under
`docs/design/` is never edited in place — propose changes via RFC
(see `docs/research/rfc-m2-registry-addendum.md` for the format).

## License

[MIT](LICENSE) © 2026 vicfei
