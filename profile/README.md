# nexus-substrate

The governance substrate for AI coding agents — adversarial review, drift-detected rules, immutable audit, closed-loop telemetry.

The agents (Claude, Codex, Gemini, OpenCode) do the engineering. nexus-agents enforces the rules they have to follow, reviews their work adversarially, and audits everything they touch.

## Status

Org created 2026-05-17 as the canonical home for the nexus-agents ecosystem. Repo migration from `github.com/williamzujkowski/nexus-*` (and related projects) is **complete** — every repo below now lives here. Old clone URLs auto-redirect, but please re-point existing remotes to `github.com/nexus-substrate/<repo>`.

## Components

### Core

- **[nexus-agents](https://github.com/nexus-substrate/nexus-agents)** — core CLI, MCP server, consensus engine, multi-CLI routing, audit chain
- **[nexus-toolkit](https://github.com/nexus-substrate/nexus-toolkit)** — E2E test suite for nexus-agents MCP tools (orchestrate, research_catalog_review, registry_import)

### Evaluation harnesses

- **[nexus-eval-template](https://github.com/nexus-substrate/nexus-eval-template)** — scaffold for new benchmark harnesses (`BenchmarkAdapter` contract)
- **[nexus-eval-swebench](https://github.com/nexus-substrate/nexus-eval-swebench)** — SWE-bench Lite/Verified/Full
- **[nexus-eval-swebench-pro](https://github.com/nexus-substrate/nexus-eval-swebench-pro)** — SWE-bench Pro (731 instances, multi-language)
- **[nexus-eval-aider-polyglot](https://github.com/nexus-substrate/nexus-eval-aider-polyglot)** — Aider polyglot, code-edit across 6 languages
- **[nexus-eval-livecodebench](https://github.com/nexus-substrate/nexus-eval-livecodebench)** — LiveCodeBench competitive-programming benchmark
- **[nexus-eval-atbench](https://github.com/nexus-substrate/nexus-eval-atbench)** — ATBench agent-trajectory safety benchmark
- **[nexus-eval-tau-bench](https://github.com/nexus-substrate/nexus-eval-tau-bench)** — TAU-bench tool-use customer-service benchmark

### MCP integration test suites

End-to-end projects that exercise specific nexus-agents MCP tool groups against a live server:

- **[codebase-intel](https://github.com/nexus-substrate/codebase-intel)** — code-intelligence tools (extract_symbols, search_codebase, repo_analyze, repo_security_plan)
- **[issue-sentinel](https://github.com/nexus-substrate/issue-sentinel)** — security pipeline (issue_triage trust classification, injection detection)
- **[memory-bench](https://github.com/nexus-substrate/memory-bench)** — memory system (memory_query, memory_stats)
- **[model-showdown](https://github.com/nexus-substrate/model-showdown)** — model comparison (delegate_to_model, create_expert, execute_expert, consensus_vote)
- **[research-to-action](https://github.com/nexus-substrate/research-to-action)** — research decision pipeline (research_discover/add/analyze, consensus_vote, memory_query)
- **[routing-oracle](https://github.com/nexus-substrate/routing-oracle)** — multi-model routing (delegate_to_model, weather_report, consensus_vote)
- **[spec-factory](https://github.com/nexus-substrate/spec-factory)** — spec execution (execute_spec, query_trace, registry_import)
- **[workflow-runner](https://github.com/nexus-substrate/workflow-runner)** — workflow templates (list_workflows, run_graph_workflow, query_trace)

### Demos

- **[repo-health-report](https://github.com/nexus-substrate/repo-health-report)** — multi-agent GitHub repo health analyzer (orchestration, expert agents, consensus voting)
- **[siteprobe](https://github.com/nexus-substrate/siteprobe)** — fast concurrent endpoint health checker (HTTP, response time, TLS expiry, DNS)

### Companion projects

- **[deterministic-agent-runtime](https://github.com/nexus-substrate/deterministic-agent-runtime)** — deterministic, event-driven agent runtime where the runtime owns control, not the LLM
- **[secure-language-stacks](https://github.com/nexus-substrate/secure-language-stacks)** — security toolchain reference for the top 15 GitHub languages (scanner configs, CI templates, nexus-agents skills)
