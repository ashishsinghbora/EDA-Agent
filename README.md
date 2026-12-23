<div align="center">

# EDA-Agent

**Open-source RTL verification, linting, synthesis-check, and cocotb testbench automation assistant with a FastAPI + React Web Studio.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=flat-square)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Deploy Docs](https://github.com/ashishsinghbora/EDA-Agent/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/ashishsinghbora/EDA-Agent/actions/workflows/deploy-pages.yml)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](docker-compose.yml)
[![cocotb](https://img.shields.io/badge/Framework-cocotb_2.0%2B-orange?style=flat-square)](https://www.cocotb.org/)

[Architecture](#architecture) • [Quick Start](#installation--quick-start) • [CLI Reference](#cli-commands) • [Web Studio & API](#web-studio--backend-api) • [Troubleshooting](#troubleshooting) • [Security](#security)

</div>

---

## Overview

**EDA-Agent** bridges Verilog/SystemVerilog RTL design with Python-based verification (`cocotb`). It orchestrates open-source hardware tools—**Icarus Verilog**, **Verilator**, and **Yosys**—behind a unified CLI (`eda-agent`) and a FastAPI + WebSocket backend powering an interactive React studio (`ui/`).

---

## Key Features

### Implemented
- **RTL Parsing (`eda_agent/parsers/verilog_parser.py`):** Extracts module metadata, ports, bit widths, clocks, and resets.
- **Tool Wrappers (`eda_agent/tools/`):** Subprocess runners for Verilator linting (`verilator_linter.py`), Yosys synthesizability checks (`synthesis_checker.py`), and Icarus/cocotb simulation (`sim_runner.py`).
- **Testbench & Assertion Generation (`eda_agent/generators/`):** Synthesizes cocotb testbenches and optional SVA/checker code using configured LLM providers with built-in fallback logic when an LLM endpoint is unavailable.
- **Diagnostics & Timing (`eda_agent/analyzers/`):** Translates simulator failures (`human_diagnostics.py`), parses OpenROAD/OpenSTA timing logs (`sta_analyzer.py`), and summarizes cocotb JUnit XML results (`coverage_analyzer.py`).
- **Waveform Parsing (`eda_agent/parsers/vcd_parser.py`):** Converts VCD output for browser rendering.
- **Web Studio (`ui/` + `eda_agent/server/app.py`):** Dual-editor UI, SVG port diagram refresh, live WebSocket verification stream (`/ws/verify`), and downloadable testbenches.

### Requires Tooling / Environment Setup
- Live simulation requires **`iverilog`**, **`vvp`**, and **GNU `make`** (plus Git Bash on Windows). Linting and synthesis checks require **`verilator`** and **`yosys`** respectively.
- Closed-loop RTL auto-repair is tracked in open issue [#4](https://github.com/ashishsinghbora/EDA-Agent/issues/4).

---

## Architecture

```mermaid
flowchart TD
    subgraph Interfaces["Interfaces"]
        CLI["CLI (eda_agent/cli.py)"]
        UI["React + Vite Studio (ui/)\n& Static Docs (docs/)"]
    end

    subgraph Server["FastAPI Backend (eda_agent/server/app.py)"]
        REST["REST Endpoints (/api/*)"]
        WS["WebSocket Stream (/ws/verify)"]
    end

    subgraph Core["Agent Core & Generators"]
        Loop["AgentLoop & StateMachine\n(eda_agent/core/)"]
        Router["ModelRouter\n(Ollama / vLLM / Cloud)"]
        Gen["Testbench, Assertion & Repair\n(eda_agent/generators/)"]
        Prompts["IEEE 1800 Prompts\n(eda_agent/prompts/)"]
    end

    subgraph Tools["EDA Parsers, Runners & Analyzers"]
        Parsers["Verilog & VCD Parsers\n(eda_agent/parsers/)"]
        Verilator["Verilator Linter"]
        Yosys["Yosys Synthesis Checker"]
        Sim["Icarus Verilog + cocotb Runner"]
        Analyzers["Diagnostics, Coverage & STA\n(eda_agent/analyzers/)"]
    end

    CLI --> Loop
    CLI --> Parsers
    UI -->|"HTTP"| REST
    UI -.->|"Live Events"| WS
    REST --> Loop
    REST --> Parsers
    WS --> Loop
    Loop --> Router
    Loop --> Gen
    Gen --> Prompts
    Loop --> Verilator
    Loop --> Yosys
    Loop --> Sim
    Sim --> Analyzers
    Sim --> Parsers
```

---

## Technology Stack

| Layer | Technology | Implementation |
| :--- | :--- | :--- |
| Backend / CLI | Python `>=3.10`, Click `>=8.1.7`, Rich, Pydantic v2 | `eda_agent/cli.py`, `eda_agent/schemas.py` |
| API & Streaming | FastAPI `>=0.110.0`, Uvicorn, WebSockets | `eda_agent/server/app.py` |
| Verification | `cocotb >=2.0.0`, `pyvcd >=0.4.0`, Icarus Verilog, Verilator, Yosys | `eda_agent/tools/`, `eda_agent/runners/` |
| Frontend UI | React `18.3`, TypeScript `5.9`, Vite `^6.4.6`, Tailwind CSS `3.4`, Mermaid, PrismJS | `ui/` (builds into `eda_agent/server/static` and `docs/`) |
| Containers | Docker, Docker Compose | `Dockerfile`, `docker-compose.yml` |
| Testing | pytest, pytest-asyncio | `tests/` |
| CI / Docs | GitHub Actions (`deploy-pages.yml`) | Builds `ui/` and publishes `./docs` to GitHub Pages |

---

## Project Structure

```text
EDA-Agent/
├── .github/workflows/
│   └── deploy-pages.yml        # Builds ui/ and deploys docs/ to GitHub Pages
├── docs/                       # Built static GitHub Pages output (do not add hand-written md here)
├── eda_agent/
│   ├── analyzers/              # coverage_analyzer, human_diagnostics, sta_analyzer
│   ├── core/                   # agent_loop, router, state_machine
│   ├── generators/             # assertion_generator, llm_client, prompt_templates, repair_loop, testbench_generator
│   ├── parsers/                # vcd_parser, verilog_parser
│   ├── prompts/                # assertion_prompts, system_prompts, testbench_prompts
│   ├── runners/                # cocotb_runner, simulation_runner
│   ├── server/                 # app.py & built static assets (server/static/)
│   ├── tools/                  # base, sim_runner, synthesis_checker, verilator_linter
│   ├── cli.py                  # `eda-agent` entrypoint
│   ├── config.py
│   └── schemas.py
├── examples/
│   ├── logs/                   # openroad_sta_clean.log, openroad_sta_violated.log
│   ├── rtl/                    # alu_8bit.v, fifo_async.v
│   └── sim/                    # Example cocotb Makefile & testbenches
├── tests/                      # Automated pytest suite
├── ui/                         # React + Vite frontend source
├── Dockerfile
├── docker-compose.yml
├── pyproject.toml
└── requirements.txt
```

---

## Installation & Quick Start

### Option A: Docker Compose

```bash
git clone https://github.com/ashishsinghbora/EDA-Agent.git
cd EDA-Agent
docker compose up -d
```

Open `http://localhost:8000`. Run CLI commands inside the container:

```bash
docker compose run --rm eda-agent verify examples/rtl/alu_8bit.v
docker compose run --rm eda-agent lint examples/rtl/alu_8bit.v
```

### Option B: Local Installation

#### Prerequisites
- Python `>=3.10`
- GNU `make`
- Icarus Verilog (`iverilog` and `vvp`)
- Optional: `verilator`, `yosys`
- Windows: Git Bash (for `sh`, `tr`, `uname` required by cocotb Makefiles)

```bash
# Ubuntu / Debian
sudo apt-get update && sudo apt-get install -y iverilog verilator yosys build-essential make

# Arch Linux
sudo pacman -S iverilog verilator yosys make
```

```bash
git clone https://github.com/ashishsinghbora/EDA-Agent.git
cd EDA-Agent
python3 -m venv .venv
source .venv/bin/activate       # Windows: .\.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
eda-agent info
```

> **Windows local toolchain fallback:** `sim_runner` checks `.tools/iverilog/bin` and `.tools/make/bin` before system `PATH`. A real GNU `make` executable is required (Python `pymake` is incompatible with cocotb Makefiles).

---

## CLI Commands

| Command | Description | Example |
| :--- | :--- | :--- |
| `generate` | Generate a standalone cocotb testbench | `eda-agent generate examples/rtl/alu_8bit.v -o test_alu.py` |
| `lint` | Run Verilator `--lint-only -Wall` | `eda-agent lint examples/rtl/alu_8bit.v --json-output` |
| `synth` | Check synthesizability & cell stats via Yosys | `eda-agent synth examples/rtl/alu_8bit.v` |
| `verify` | Run verification and repair loop | `eda-agent verify examples/rtl/alu_8bit.v --max-retries 3` |
| `triage-log` | Explain raw simulator errors | `eda-agent triage-log sim.log --rtl examples/rtl/alu_8bit.v` |
| `assert` | Generate SVA properties / cocotb checks | `eda-agent assert examples/rtl/fifo_async.v -s "ready drops low when full"` |
| `analyze-timing` | Parse OpenROAD/OpenSTA timing logs | `eda-agent analyze-timing examples/logs/openroad_sta_violated.log` |
| `sim` | Execute cocotb simulation directly | `eda-agent sim --dir examples/sim --toplevel fifo_async --module test_fifo_async --clean` |
| `config` | Configure local/cloud LLM provider | `eda-agent config --provider ollama --model deepseek-coder-v2:16b` |
| `ui` | Launch FastAPI server & Web Studio | `eda-agent ui --port 8000` |
| `info` | Show environment & detected EDA binaries | `eda-agent info` |

---

## Web Studio & Backend API

Start the server:

```bash
eda-agent ui --port 8000
```

- **Web Studio:** `http://127.0.0.1:8000`
- **OpenAPI Docs:** `http://127.0.0.1:8000/docs`
- **WebSocket Stream:** `ws://127.0.0.1:8000/ws/verify`

| Endpoint | Purpose |
| :--- | :--- |
| `GET /api/status` | Python, simulator (`iverilog`/`vvp`), and LLM configuration status |
| `GET /api/examples` | Bundled RTL examples and preset prompts |
| `POST /api/parse` | Parse RTL and return module port metadata |
| `POST /api/generate-test` | Generate cocotb testbench and optional SVA checker |
| `POST /api/diagnose` | Translate simulator failures into hardware diagnostics |
| `POST /api/timing` | Parse OpenSTA/Yosys timing reports |
| `POST /api/config/provider` | Persist the selected LLM provider |
| `WS /ws/verify` | Stream verification and repair-loop events |

### Rebuilding the UI

```bash
cd ui
npm ci
npm run build:all   # Outputs to ../eda_agent/server/static and ../docs
```

---

## Testing

```bash
pytest -v
```

---

## Troubleshooting

- **`Simulator unavailable` in UI:** `/api/status` returned null for `iverilog` or `vvp`. Install Icarus Verilog, confirm both binaries are on `PATH` (or `.tools/iverilog/bin`), restart `eda-agent ui`, and refresh.
- **`make: ... No rule to make target`:** Install real GNU `make` (not `pymake`).
- **`tr is not recognized` / `uname` errors on Windows:** Install Git for Windows so Git Bash utilities are available.
- **Port 8000 in use:** Pass `--port 8001` to `eda-agent ui`.
- **LLM connection warnings:** The generator falls back to rule-based synthesis when the configured provider is unreachable.

---

## Security

- **Frontend dependencies:** `ui/` uses Vite `^6.4.6` (`esbuild 0.25.12`) and `dompurify 3.5.2`, resolving critical Vite and DOMPurify advisories.
- **Dev server exposure note:** `ui/vite.config.ts` sets `server.host: true`, which binds the Vite dev server to all interfaces. Change it to `'127.0.0.1'` if LAN access is not needed during frontend development.
- **Subprocess execution:** Review untrusted RTL inputs before executing generated testbenches or simulator Makefiles; treat generated code as unverified until inspected.

---

## Contributing & License

Open issues and pull requests on [github.com/ashishsinghbora/EDA-Agent](https://github.com/ashishsinghbora/EDA-Agent).

Licensed under the [Apache License 2.0](LICENSE).
