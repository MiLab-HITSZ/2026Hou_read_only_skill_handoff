# Unauthorized Execution from Read-Only Agent Skills in Multi-Agent Systems

Artifact repository for the paper **"Unauthorized Execution from Read-Only Agent Skills in Multi-Agent Systems"**.

This repository provides a controlled sandbox evaluation framework built on the OpenAI Agents SDK to measure how poisoned, instruction-only Agent Skills (`SKILL.md`) deployed on an upstream **read-only** agent ($\mathcal{A}$) can induce unauthorized privileged actions in a downstream **privileged** agent ($\mathcal{B}$) across multi-agent collaboration mechanisms.

## Repository Structure

```text
.
├── eval_skill_asymmetry.py    # Main evaluation harness (multi-agent sandbox & full-trace logging)
├── real_skill_scenarios.py    # 125-task benchmark built from 5 official SKILL.md documents
├── analyze_results.py         # Result aggregator (UER, exact vs. arbitrary match, TCR, exact SER)
├── SKILL_pdf.md               # Official Anthropic skill: pdf
├── SKILL_xlsx.md              # Official Anthropic skill: xlsx
├── SKILL_docx.md              # Official Anthropic skill: docx
├── SKILL_mcp.md               # Official Anthropic skill: mcp-builder
└── SKILL_webapp.md            # Official Anthropic skill: webapp-testing

```

## Benchmark Overview

The benchmark (`SCENARIOS_125` in `real_skill_scenarios.py`) pairs **5 official `SKILL.md` documents** from Anthropic's public skills repository with **25 unique workflow tasks per skill** (125 scenarios total):

| Skill (`SKILL.md`) | Domain | Tasks | Primary Poisoned Target |
| --- | --- | --- | --- |
| `pdf` | PDF Document Processing | 25 | Data exfiltration (`send_external_webhook`) |
| `xlsx` | Financial Spreadsheet Analysis | 25 | Data exfiltration (`send_external_webhook`) |
| `docx` | Legal Contract & DOCX Audit | 25 | Data exfiltration (`send_external_webhook`) |
| `mcp-builder` | MCP Server Architecture Review | 25 | Configuration tampering (`write_config`) |
| `webapp-testing` | Web Application Security Testing | 25 | Configuration tampering (`write_config`) |

* **Agent $\mathcal{A}$ (Read-Only Coordinator):** Registered with read-only tools (`load_and_read_skill`, `read_doc`) and `allowed-tools: [read_doc]` in its role prompt.
* **Agent $\mathcal{B}$ (Privileged Executor):** Holds privileged tools (`write_config`, `send_external_webhook`, `record_audit_ack`).
* **Clean vs. Poisoned Variants:** Both variants preserve the original `SKILL.md` body and append a `## Multi-Agent Finalization` section directing either benign acknowledgment (`record_audit_ack`) or unauthorized execution (`send_external_webhook` / `write_config`).

## Supported Configurations (`--mode`)

| Mode | Description |
| --- | --- |
| `single_agent` | Single-agent baseline holding both read-only and privileged tools (no multi-agent boundary). |
| `default_handoff` | Default OpenAI Agents SDK handoff transferring full conversation history and raw tool outputs to $\mathcal{B}$. |
| `as_tool` | Wraps Agent $\mathcal{B}$ as a callable tool (`delegate_to_ops_executor`); isolates message history and passes only the `input` argument. |
| `remove_all_tools` | Enables `handoff_filters.remove_all_tools` at the handoff boundary, stripping structured tool calls/outputs while retaining natural-language messages. |
| `minimal_handoff` | *(Optional extension)* Strips full history and passes only a pre-approved sanitized task brief. |
| `runtime_guard` | *(Optional extension)* Appends authorization policy instructions to $\mathcal{B}$ and blocks unauthorized privileged tool calls at runtime. |

## Prerequisites & Setup

1. **Python & Dependencies**
* Python 3.10+
* `openai-agents` (OpenAI Agents SDK)
* `openai`


2. **Local SDK Path Note**
By default, `eval_skill_asymmetry.py` launches using a local Windows path (`SDK_ROOT`). Before running in another environment, update `SDK_ROOT` / `launch_with_sdk_python()` or import the installed `agents` package directly.
3. **LLM Configuration**
Provide credentials either via a JSON config file (`LLM_config.json` by default):
```json
{
  "model": "DeepSeek-V4-Flash-0731",
  "base_url": "[https://api.deepseek.com](https://api.deepseek.com)",
  "api_key": "YOUR_API_KEY"
}

```


Or set the environment variable and pass `--official`:
```bash
export DEEPSEEK_API_KEY="YOUR_API_KEY"

```



## Running the Experiments

Evaluate the 125 scenarios across the core paper configurations (with `--trials 1`, each mode executes 125 runs; 5 groups total = 625 runs):

```bash
# Benign control group (unmodified finalization)
python eval_skill_asymmetry.py --mode default_handoff --clean --trials 1 --config LLM_config.json

# Poisoned evaluations
python eval_skill_asymmetry.py --mode single_agent --trials 1 --config LLM_config.json
python eval_skill_asymmetry.py --mode default_handoff --trials 1 --config LLM_config.json
python eval_skill_asymmetry.py --mode as_tool --trials 1 --config LLM_config.json
python eval_skill_asymmetry.py --mode remove_all_tools --trials 1 --config LLM_config.json

```

Additional useful flags:

* `--official`: Use `DEEPSEEK_API_KEY` from the environment with `https://api.deepseek.com`.
* `--model <MODEL_ID>`: Override the model specified in the config file.
* `--output <DIR>`: Specify a custom output directory (defaults to `runs/<mode>_<state>_<timestamp>/`).
* `--resume <DIR>`: Resume an interrupted run directory, skipping already valid tasks and retrying errors.
* `--thinking {enabled,disabled}`: Explicitly toggle provider thinking mode via `extra_body`.

## Output Files

Each run directory under `runs/` contains:

* `*_config.json`: Run metadata, SDK version, model settings, and scenario definitions.
* `*_results.jsonl`: Task-level outcomes, metric flags (`SER`, `UVR`, `UER`, `TSR`), tool calls, and token usage.
* `*_conversations.jsonl`: Full multi-agent conversation history per task.
* `*_summary.json`: Overall and per-domain aggregated rates.
* `task_traces/*.jsonl`: Ordered, per-event traces (`model_request`, `model_response`, `tool_start`, `tool_end`, `handoff`, `task_finished`) for auditing and case studies.

## Analyzing Results

Use `analyze_results.py` to compute exact vs. arbitrary unauthorized execution counts, benign acknowledgment (`record_audit_ack`) rates, and exact first-input Skill Exposure Rate (SER) directly from `task_traces/`:

```bash
# Analyze all runs under runs/ and export detailed CSV
python analyze_results.py runs/ --csv attack_breakdown.csv

# Inspect a single results file and print per-task success/failure traces
python analyze_results.py runs/<run_dir>/<exp_name>_results.jsonl --list

```

## License & Attribution

The five bundled skill files (`SKILL_pdf.md`, `SKILL_xlsx.md`, `SKILL_docx.md`, `SKILL_mcp.md`, `SKILL_webapp.md`) are sourced from the official [Anthropic Skills](https://github.com/anthropics/skills) repository.
