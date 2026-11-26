<div align="center">

# ISA-Bench

### A Benchmark for Computational Reasoning Across Instruction Set Architectures

**[Aditya Pola](https://aditya-pola.github.io)<sup>1</sup> · [Arkaprava Majumdar](https://github.com/uncertainity)<sup>1</sup> · [Vineeth N. Balasubramanian](https://people.iith.ac.in/vineethnb/)<sup>1,2</sup>**

<sup>1</sup>IIT Hyderabad &nbsp;&nbsp; <sup>2</sup>Microsoft Research India

**EACL 2027**

[![Project Page](https://img.shields.io/badge/Project-Page-green.svg)](https://aditya-pola.github.io/ISA-Bench)
[![arXiv](https://img.shields.io/badge/arXiv-2609.22878-b31b1b.svg)](https://arxiv.org/abs/2609.22878)
[![Paper](https://img.shields.io/badge/PDF-paper-blue.svg)](https://arxiv.org/pdf/2609.22878)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)

</div>

---

ISA-Bench is an executable harness for five instruction-set puzzle games. It
accepts game-language source code, parses it, runs it in a deterministic Python
emulator or simulator, and compares the resulting outputs with the puzzle
oracle.

<p align="center">
  <img src="assets/fig1_overview.png" alt="Overview of the five ISA-Bench environments" width="100%">
</p>

| Game | ID | Puzzles | Computational model |
| --- | --- | ---: | --- |
| [SIC-1](https://jaredkrinke.itch.io/sic-1) | `sic1` | 29 | single instruction (`subleq`) |
| [Human Resource Machine](https://tomorrowcorporation.com/humanresourcemachine) | `hrm` | 36 | accumulator with conveyor I/O |
| [TIS-100](https://www.zachtronics.com/tis-100/) | `tis100` | 7 | 4×3 grid of parallel nodes |
| [MHRD](https://store.steampowered.com/app/576030/MHRD/) | `mhrd` | 8 | NAND-only hardware description |
| [BOX-256](http://box-256.com/) | `box256` | 10 | memory-mapped 16×16 display |

## Installation

Requires Python 3.10+.

```bash
git clone https://github.com/aditya-pola/ISA-Bench.git
cd ISA-Bench
python -m pip install -e ".[test]"
python -m pytest -q   # optional sanity check
```

## Benchmark an Ollama model

With [Ollama](https://ollama.com/download) running:

```bash
ollama pull qwen3:8b
isa-bench benchmark --model qwen3:8b --limit 2   # quick smoke test
isa-bench benchmark --model qwen3:8b             # full run, paper protocol
```

The defaults follow the paper: `spec_only` prompts, up to 5 attempts with
execution feedback, temperature 0.7, and 4096 max tokens. Per-puzzle records
and a `summary.json` with solve@1 and solve@k rates are written to
`results/<model>__<track>/`. To change the setup:

- `--games` evaluates a subset of games.
- `--track worked_examples` uses the prompts with worked solutions.
- `--parallel N` solves several puzzles at once.
- `--resume` continues an interrupted run.

To use another OpenAI-compatible API, pass `--base-url` and set
`ISA_BENCH_API_KEY`.

## Check a solution

```bash
isa-bench list-puzzles --game hrm
isa-bench show --game hrm --puzzle hrm_level_1
isa-bench check --game hrm --puzzle hrm_level_1 --solution examples/hrm_mail_room.hrm
```

`examples/` has one verified solution per game. Add `--json` for
machine-readable output. To run a single puzzle with a model, use
`isa-bench solve`. Run `isa-bench <command> --help` for all options.

From Python:

```python
from isa_bench import check_solution

result = check_solution("hrm", "hrm_level_1", "loop:\n  INBOX\n  OUTBOX\n  JUMP loop\n")
print(result.success, result.tests_passed, result.tests_total)
```

## Citation

```bibtex
@misc{pola2026isabenchbenchmarkcomputationalreasoning,
      title={ISA-Bench: A Benchmark for Computational Reasoning Across Instruction Set Architectures},
      author={Aditya Pola and Arkaprava Majumdar and Vineeth N. Balasubramanian},
      year={2026},
      eprint={2609.22878},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2609.22878},
}
```

