## Hi, I'm Ihar 👋

I spend my days between Rust's borrow checker and LLMs that don't always do what they're told.
Somewhere in between live agents, vector search, MCP servers and a little language of my own
from the Lisp family, made for trading strategies, and that's the stuff I enjoy building.

---

<p align="center">
  <a href="https://github.com/northelks/norsty">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="img/norsty-dark.png">
      <img src="img/norsty-light.png" width="120" alt="Norsty">
    </picture>
  </a>
</p>

<p align="center"><b>AI agents that research the market and write their strategies in their own Lisp</b></p>

Norsty runs LLM agents as processes: Unix-style pids, signals and quotas, Erlang/OTP-style
mailboxes and supervisors that restart them, and a journal that replays any run. Agents read
the market in Point & Figure, write their own strategies in a small Lisp, and trade them on
paper, only once the evidence holds.

**No black-box AI trading.** Agents write strategies as short programs you can read, and
nothing trades until it survives the tests.

<a href="https://github.com/northelks/norsty">
  <img src="https://raw.githubusercontent.com/northelks/norsty/main/docs/img/hero.jpg" alt="Norsty Terminal on the demo market" width="100%">
</a>

- 📈 **A chart you can grep.** Every Point & Figure chart is also a sentence of tokens like
  `X4 O3 X5`, so a pattern search over the whole market is one command:
  `norsty grep 'X.= O.. X.>'`, with each match dated by the bar it became known.
- 📜 **Strategies in their own Lisp.** Agents don't hide ideas in weights: they write a dozen
  lines of Norsty Lisp you can read in a minute. A checker answers with errors the agent can fix,
  and hard risk limits stay in Rust, out of its reach.
- 🔍 **Memory that can't cheat.** "Have I seen a chart like this before?" Hybrid vector + BM25
  search on Qdrant Edge finds it, but only among facts known at that moment, so the past never
  borrows from the future.
- 🚦 **Six gates before a single paper trade.** Checker, scenarios, years of simulated history, a
  held-out period the writer never saw, a broker emulator and a month in the shadow. Most ideas
  stop on the way, and that's the point.
- 🔌 **Claude Code at the wheel.** Through an MCP server, Claude can read a chart, start an agent
  or ask why a gate said no. The only thing it can't do is place an order.

<p>
  <a href="https://github.com/northelks/norsty/releases/latest"><img src="https://img.shields.io/github/v/release/northelks/norsty?include_prereleases&label=download&color=f59e0b" alt="Download"></a>
  <img src="https://img.shields.io/badge/rust-stable%2C%202024%20edition-orange?logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-black?logo=apple" alt="macOS">
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License">
</p>

---

### 🧰 What I work with

**Rust:** tokio · axum · serde · thiserror · tracing · clap · rayon · GPUI for desktop apps<br>
**AI & LLMs:** Claude · Claude Code · MCP servers · typed LLM functions with JSON Schema (schemars) · local models with mistral.rs on Metal · Qwen3<br>
**Search & RAG:** Qdrant (Edge, embedded) · dense + BM25 hybrid search with RRF · embeddings with fastembed (BGE)<br>
**Data:** SQLite (rusqlite) · Apache Arrow & Parquet · event sourcing · deterministic replay<br>
**Languages:** a Lisp-family DSL of my own: reader, checker, formatter, interpreter<br>
**Quality:** proptest · cargo-fuzz · divan benchmarks · clippy with warnings denied · cargo-deny<br>
**Markets:** Point & Figure · backtesting · Alpaca API
