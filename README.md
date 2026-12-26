<div align="center">

  <img src="assets/banner.svg" alt="Kevin Ruschman (@kruschdev)" width="100%" />

  <br/><br/>

  [krusch.dev](https://krusch.dev) · [Resume](https://krusch.dev/resume) · [Articles](https://krusch.dev/articles/) · [X @kruschdev](https://x.com/kruschdev) · [LinkedIn](https://www.linkedin.com/in/kevin-saylor-ruschman-1080493a3/) · [Hugging Face](https://huggingface.co/krush420)

</div>

<br/>

**Stay databased.** Language models are stateless candidate generators, so truth belongs in ACID databases (PostgreSQL, SQLite WAL, HydraDB), AST graphs, and Linux sandboxes. I build local-first infrastructure across TypeScript/Node.js, Python, and Rust to keep AI coding agents grounded across real multi-repo codebases.

---

## How My Stack Works

Every session runs through three MCP (Model Context Protocol) layers:

```text
+---------------------------------------------------------------------+
| TIER 1: SESSION MEMORY & INVARIANTS                                 |
|   krusch-context-mcp                                                |
|   Decisions, rules, and SHA-256 stale-drift checks                  |
+----------------------------------+----------------------------------+
                                   |
                                   v
+---------------------------------------------------------------------+
| TIER 2: CODE, OS & GRAPH EXPLORATION                                |
|   krusch-git     : Git DAG, AST symbols, caller/callee graphs       |
|   krusch-fs-mcp  : OS configs, docs, PDFs, redacted .env pages      |
|   HydraScope     : OpenCypher graph, 2-hop blast radius, ADRs       |
+----------------------------------+----------------------------------+
                                   |
                                   v
+---------------------------------------------------------------------+
| TIER 3: GROUNDED EXECUTION & VERIFICATION                           |
|   grounded-harness      : Pre-edit schemas, loop & exit checks      |
|   krusch-coding-harness : Sandbox tests & ACID apply journal        |
+---------------------------------------------------------------------+
```

[`krusch-stack`](https://github.com/kruschdev/krusch-stack) wires these tiers behind one local CLI and MCP server, and [`@krusch/toolkit`](https://github.com/kruschdev/toolkit) provides unit-tested runtime modules agents can import directly. Local GPUs run stateless `$0` checks and adversarial code audits; durable state always stays ACID in SQLite, PostgreSQL, and HydraDB.

---

## The Tools I Use Every Day

| Tool | Layer | What It Does |
| :--- | :--- | :--- |
| [**`krusch-context-mcp`**](https://github.com/kruschdev/krusch-context-mcp) | Tier 1 | Working memory (`retrieve`, `remember`, `revise`, `nudge`, `health`) on SQLite WAL + FTS5 (optional PostgreSQL + pgvector). Anchors decisions to exact file line spans with SHA-256 hashes so edited code flags `STALE_DRIFT`. |
| [**`krusch-git`**](https://github.com/kruschdev/krusch-git) | Tier 2A | Git DAG indexer, AST symbol search, and inbound/outbound caller-callee dependency graphs for blast-radius checks before changing public interfaces. |
| [**`krusch-fs-mcp`**](https://github.com/kruschdev/krusch-fs-mcp) | Tier 2B | OS filesystem and multi-node fleet page memory. Indexes system configs, docs, PDFs, and secret-redacted `.env` keys into bounded page trees with per-page SHA-256 drift checks. |
| [**`HydraScope`**](https://github.com/kruschdev/HydraScope) | Tier 2C | OpenCypher graph on self-hosted HydraDB `v0.4.0` mapping repos, symbols, env reads, 2-hop cross-repo blast radius, and superseded architecture decisions. |
| [**`krusch-coding-harness`**](https://github.com/kruschdev/krusch-coding-harness) | Tier 3 | Stages diffs in network-disabled `Bubblewrap` sandboxes, runs tests, and applies verified changes through an ACID PostgreSQL write-ahead journal with atomic `renameSync` swaps and `SIGKILL` crash recovery. |
| [**`grounded-harness`**](https://github.com/kruschdev/grounded-harness) | Tier 3 | Pre-loads workspace schemas before the first edit, blocks duplicate tool spin-loops, and blocks agent exit until tests and static checks pass. |
| [**`krusch-stack`**](https://github.com/kruschdev/krusch-stack) | Bundle | Single local CLI and MCP gateway with lazy tool loading so context windows stay lean. |
| [**`@krusch/toolkit`**](https://github.com/kruschdev/toolkit) | Library | `40` unit-tested JS/TS and Python runtime modules (HTTP/SSE, DNS-pinned `fetch`, SQLite/Postgres pools, idempotency, RBAC, hash-chained audit logs) plus sub-millisecond AST security checks. |

---

## How I Code

- **Stay databased & ACID:** Decisions, state transitions, and multi-file apply journals go into transactional stores, never loose scratch files or ephemeral chat history.
- **Spec first, narrow blast radius:** Freeze interface contracts before multi-file edits, inspect callers and env dependencies upfront, keep parallel work on disjoint files, and wire shared entrypoints in one pass.
- **Sandbox & audit before touching disk:** Run isolated test suites, check diffs against saved project invariants, and use local GPUs for `$0` adversarial second-opinion passes before I review the diff.
- **Local commits until review:** Every commit stays local until I verify the diff and test output. Nothing gets pushed or opened as a PR without my explicit approval.

---

## Quick Start

Requires Node.js 22+ and runs locally on SQLite (no GPU or Docker needed). `demo` runs an offline walkthrough, and `init` writes MCP config entries with lazy tool loading:

```bash
npx krusch-stack demo
npx krusch-stack init --ide all --defer-tools
```

---

## Open-Source Contributions

Merged bug fixes and features across external Rust, TypeScript, and Python codebases:

- [**`hydra-db/selfgraph`**](https://github.com/hydra-db/selfgraph/pulls?q=is%3Apr+author%3Akruschdev+is%3Amerged): 9 merged PRs (Rust/TS temporal graph schema lineage, endpoint canonicalization, contradiction ordering)
- [**`pascalorg/editor`**](https://github.com/pascalorg/editor/pulls?q=is%3Apr+author%3Akruschdev+is%3Amerged): 10 landed PRs across 6 issues (TypeScript/Three.js i18n, collision checks, asset license docs, sloped-wall and camera fixes)
- [**`julianosig/easi.run`**](https://github.com/julianosig/easi.run/pulls?q=is%3Apr+author%3Akruschdev+is%3Amerged): 8 merged PRs (Rust Wayland/CDP browser runner)
- [**`itsthecsguy/ratchet`**](https://github.com/itsthecsguy/ratchet/pulls?q=is%3Apr+author%3Akruschdev+is%3Amerged): 2 merged PRs (Rust agent-hook tamper guards and shared fail-open hooks)
- [**`trycua/cua#8517`**](https://github.com/trycua/cua/pull/8517) (Rust Linux AT-SPI editable text reading), [**`RouteWorks/RouterArena#169`**](https://github.com/RouteWorks/RouterArena/pull/169) (routing benchmark), and [**`NousResearch/hermes-agent#153023`**](https://github.com/NousResearch/hermes-agent/pull/153023) (plugin catalog)

Full architecture write-ups and raw SHA-256 benchmark logs live on [krusch.dev](https://krusch.dev) and [Hugging Face](https://huggingface.co/datasets/krush420/sovereign-g4-benchmarks). Stay databased.
