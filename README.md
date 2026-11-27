# Cricm

**Local-first AI tooling and focused desktop and mobile apps.**

I build small, deterministic, inspectable developer tools for working with
language models and agents, plus a few polished end-user apps. Everything is
designed to run offline by default, fail closed, and be easy to review: no
hidden network calls, no silent data mutation, and no credentials required to
try a project.

---

## Featured projects

| Project | What it does | Stack |
| --- | --- | --- |
| [**Twilight**](https://github.com/whyyouwant10-sketch/twilight) | Focused, open-source Twitch client for Linux and Windows: live discovery, HLS playback, chat, favorites, archives, and a deterministic demo fallback, mo ads. | TypeScript |
| [**NetScope**](https://github.com/whyyouwant10-sketch/NetScope) | Android network monitoring app for inspecting live connection and traffic data. | Kotlin |
| [**agent-guard**](https://github.com/whyyouwant10-sketch/agent-guard) | Non-executing, deny-by-default command policy engine for agents. Evaluates requests against a TOML/JSON policy and writes a JSONL audit trail without ever spawning a process. | Rust |
| [**mcp-shield**](https://github.com/whyyouwant10-sketch/mcp-shield) | Static, non-executing security scanner for MCP and tool definitions. Reports explainable findings with stable rule IDs and bounded evidence. | Python |
| [**jsonguard**](https://github.com/whyyouwant10-sketch/jsonguard) | Safe extraction and JSON Schema validation of structured model output, with duplicate-key detection and bounded, auditable repairs. | TypeScript |
| [**llm-cache**](https://github.com/whyyouwant10-sketch/llm-cache) | Local SQLite cache and proxy for OpenAI-compatible requests, with semantic cache keys and cost statistics. | Go |

## More projects

- [**mcp-forge**](https://github.com/whyyouwant10-sketch/mcp-forge) — Deterministic generator that turns OpenAPI 3 specs into TypeScript MCP server skeletons. `TypeScript`
- [**ragpocket**](https://github.com/whyyouwant10-sketch/ragpocket) — Local BM25 retrieval over folders with deterministic citations and optional embedding plugins. `Python`
- [**evalkit**](https://github.com/whyyouwant10-sketch/evalkit) — Fixture-driven, offline LLM evaluation harness with YAML cases, mock providers, and HTML reports. `Python`
- [**mcp-probe**](https://github.com/whyyouwant10-sketch/mcp-probe) — Fixture-first MCP inspection, schema validation, fuzzing, and session replay. `TypeScript`
- [**promptlint**](https://github.com/whyyouwant10-sketch/promptlint) — Offline prompt linter for unresolved variables, contradictory instructions, and injection patterns. `Python`
- [**ctxpack**](https://github.com/whyyouwant10-sketch/ctxpack) — Git-aware context packer that emits deterministic, budgeted Markdown or JSON. `Rust`
- [**agentlog**](https://github.com/whyyouwant10-sketch/agentlog) — Deterministic JSONL trace normalizer with a standalone, offline HTML timeline. `TypeScript`
- [**modelfit**](https://github.com/whyyouwant10-sketch/modelfit) — Offline GGUF memory-fit and rough decode-speed estimator for local models. `Python`
- [**morphmenu**](https://github.com/whyyouwant10-sketch/morphmenu) — Safe, dry-run-first file conversion planner and executor. `Python`
- [**tokencost**](https://github.com/whyyouwant10-sketch/tokencost) — Provider-neutral token and model cost estimation. `Python`

## How I build

- **Offline by default.** Tools should work without network access, credentials, or a model download unless the user opts in.
- **Deterministic and reviewable.** Stable ordering, stable IDs, and reports that can be diffed and audited.
- **Fail closed.** Ambiguity, malformed input, and missing policy should deny or error, not guess.
- **Non-destructive.** Dry runs are the default; writes and repairs are explicit, bounded, and logged.
- **Tested.** Every project ships with regression tests and a CI workflow.

## Stack

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-6E56CF?style=flat-square)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Links

- GitHub: [@whyyouwant10-sketch](https://github.com/whyyouwant10-sketch)
- Issues and feature requests: open an issue on the relevant repository

---

<sub>Most projects are early (0.1.x) and intentionally small. Review the README and `docs/SPEC.md` in each repository for the exact behavior and limitations.</sub>
