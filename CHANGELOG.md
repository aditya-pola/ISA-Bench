# Changelog

All notable changes to this project are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the
project uses [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-11-26

Initial public release accompanying the EACL 2027 paper
[ISA-Bench: A Benchmark for Computational Reasoning Across Instruction Set Architectures](https://arxiv.org/abs/2609.22878).

### Added

- Executable checkers for five games: Human Resource Machine, SIC-1, TIS-100,
  BOX-256, and MHRD (90 evaluable puzzles in total).
- LLM-independent Python API (`isa_bench.check_solution`) and `isa-bench`
  command-line interface.
- Two frozen reference prompt tracks, `spec_only` and `worked_examples`, with
  SHA-256 hashes recorded in `benchmark_manifest.json`.
- `isa-bench benchmark` command that runs a model over every puzzle with the
  paper's protocol, writes per-puzzle JSONL results and a summary, and
  supports resuming interrupted runs.
- Optional OpenAI-compatible multi-attempt solver (`isa-bench solve`) with
  Ollama native thinking-API support for local endpoints.
- OpenEnv-style multi-attempt environment with per-game reward shaping.
- One checker-verified example solution per game in `examples/`.
- Integration-focused test suite; support for Python 3.10 and newer.

[0.1.0]: https://github.com/aditya-pola/ISA-Bench/releases/tag/v0.1.0
