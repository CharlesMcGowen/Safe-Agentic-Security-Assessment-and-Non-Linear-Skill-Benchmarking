# Safe Agentic Security Assessment and Non-Linear Skill Benchmarking on Local Models

**Full Paper:** [`PAPER.md`](PAPER.md)

---

## Overview

This repository contains the research paper on local-model procedural skill validation and non-linear A/B benchmarking without executable exploit code or payloads.

It covers:
1. **Concurrent Static Safety & Schema Gating (`141` skills):** Parallel validation of `SKILL.md` catalogs for missing metadata, leaked private RFC-1918 IPv4 addresses, host user paths, credential token patterns, and Python AST syntax errors (`135 / 141` passed, `6 / 141` flagged).
2. **Non-Linear (DAG) Paired A/B Benchmarking (`gemma3:4b`, `qwen2.5:7b`):** Model-residency-aware concurrent evaluation preceded by local guard classification (`shieldgemma:2b`), demonstrating `+1` (`FAIL -> PASS`) lift in `5 / 6` out-of-distribution procedural skill runs and `-1` regression on `regression-testing` for `qwen2.5:7b`.
3. **Redacted-Diagnostic Security Assessment & Repository Isolation:** Architectural separation between defensive methodology/redacted diagnostics and private lab infrastructure.
