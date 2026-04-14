# matlab-upskill

A collection of Claude Code skills for MATLAB/Simulink development. These skills teach Claude how to write, test, review, debug, and simulate MATLAB code — following MathWorks conventions and best practices.

## What is this?

This repository provides **skills** — plain Markdown files that give Claude Code specialized knowledge and workflows for MATLAB/Simulink tasks. Instead of explaining how to write a unit test every time you ask, a skill encodes that workflow once and Claude follows it consistently.

Think of skills as domain-specific instruction manuals that Claude reads before helping you with a task.

## Quick Start

### 1. Prerequisites

Before using these skills you need:

- **MATLAB R2020b or later** installed and added to your system PATH
- **Claude Code** installed (`npm install -g @anthropic-ai/claude-code`)
- **MATLAB MCP Server** configured (see [setup instructions below](#setting-up-the-matlab-mcp-server))
- Simulink + Simulink Test (only needed for `simulink-*` skills)
- MATLAB R2025a or later (only needed for `matlab-creating-live-scripts`)

### 2. Clone this repository

```bash
git clone https://github.com/er-longlh/er-matlab-upskill.git
cd er-matlab-upskill
```

### 3. Use a skill

Open a MATLAB project in Claude Code and reference a skill by name:

```
Use the matlab-testing skill to write unit tests for my solver function.
```

Claude will load the skill and follow its workflow automatically.

---

## Available Skills

| Skill | Description | When to use |
|---|---|---|
| `aerospace-engineer` | Senior aerospace engineer persona for 6-DoF flight simulation code | Reviewing equations of motion, coordinate transforms, GNC, Monte Carlo analysis |
| `matlab-building-apps` | Build MATLAB apps with uifigure, uigridlayout, callbacks, and uihtml | Creating or modifying App Designer UIs programmatically |
| `matlab-creating-live-scripts` | Author MATLAB Live Scripts as plain-text `.m` files with rich text and LaTeX | Writing `.mlx`-equivalent scripts in R2025a+ |
| `matlab-debugging` | Diagnose runtime errors via MCP eval, `fprintf` instrumentation, and workspace inspection | Tracking down crashes, wrong outputs, NaN/Inf values |
| `matlab-modernizing-code` | Replace deprecated APIs (`trainNetwork`, `csvread`, `datenum`, etc.) with current equivalents | Updating older MATLAB code to modern syntax |
| `matlab-reviewing-code` | Code quality review using `check_matlab_code` and MathWorks coding standards | Catching style issues, performance problems, and anti-patterns |
| `matlab-testing` | Write and run `matlab.unittest.TestCase`-based unit test suites | Writing tests, checking coverage, CI/CD integration |
| `simulink-baseline-test` | Create `sltest.TestCase`-based regression/baseline tests for Simulink models | Preventing regressions in Simulink model outputs |
| `simulink-interactions` | Inspect and modify open Simulink models via `get_param`/`set_param` | Querying or changing block parameters from Claude |
| `simulink-simulation` | Run simulations with `Simulink.SimulationInput`, `sim`, and `parsim` | Running single or parallel simulations programmatically |

---

## Skill Structure

Each skill lives in its own directory:

```
matlab-testing/
├── SKILL.md          ← Core skill definition (always present)
├── manifest.yaml     ← Tooling metadata (requirements, version)
├── reference/        ← Deep-dive guidance loaded on demand
│   ├── mocking-guidance.md
│   └── ...
└── scripts/          ← Reusable helper scripts (some skills)
    └── printCoverageGaps.m
```

`SKILL.md` is the entry point. It contains a YAML frontmatter block with the skill name and description, followed by the workflow Claude follows when the skill is active.

---

## Setting Up the MATLAB MCP Server

The MATLAB MCP Core Server is what lets Claude Code actually run MATLAB code on your machine. Without it, Claude can read and write `.m` files but cannot execute them or inspect results.

### What it provides

| MCP Tool | What it does |
|---|---|
| `evaluate_matlab_code` | Run a MATLAB code string and capture output |
| `run_matlab_file` | Execute a `.m` script file |
| `run_matlab_test_file` | Run MATLAB unit test files with detailed results |
| `check_matlab_code` | Static analysis — style, errors, and performance hints |
| `detect_matlab_toolboxes` | List the installed MATLAB version and toolboxes |

### Install

**Step 1 — Download the binary**

Go to the [matlab-mcp-core-server releases page](https://github.com/matlab/matlab-mcp-core-server/releases) and download the binary for your platform (macOS, Windows, or Linux).

**Step 2 — Register it with Claude Code**

```bash
claude mcp add --transport stdio matlab -- /full/path/to/matlab-mcp-core-server-binary
```

Replace `/full/path/to/matlab-mcp-core-server-binary` with the actual path where you saved the binary.

**Step 3 — Verify it works**

Start a new Claude Code session in any MATLAB project and ask:

```
Can you run 2+2 in MATLAB?
```

Claude should return `4`. If it does, the MCP server is working.

**To remove the server later:**

```bash
claude mcp remove matlab
```

> The server starts a MATLAB process automatically when Claude Code needs it. You do not need to launch MATLAB manually.

---

## Rules and Coding Standards

The `rules/` directory contains supplementary reference documents:

| File | Contents |
|---|---|
| `rules/matlab-coding-standards.md` | MathWorks naming conventions, formatting rules, and code organization guidelines |
| `rules/matlab-performance-optimization.md` | Vectorization, preallocation, and other performance best practices |

These are referenced by skills like `matlab-reviewing-code` and `matlab-modernizing-code`.

---

## Troubleshooting

**Claude doesn't seem to be following the skill workflow**
Make sure you referenced the skill by name in your message, e.g. `Use the matlab-testing skill to...`. Claude selects skills automatically based on context, but being explicit helps.

**The MCP server isn't connecting**
- Check that the binary path in `claude mcp add` is correct and the file is executable (`chmod +x` on macOS/Linux).
- Make sure MATLAB is on your system PATH (`matlab -batch "disp('ok')"` should print `ok` in your terminal).

**I get "toolbox not found" errors**
Run `detect_matlab_toolboxes` in a Claude session to see what is installed. Some skills require Simulink, Simulink Test, or Statistics and Machine Learning Toolbox.
