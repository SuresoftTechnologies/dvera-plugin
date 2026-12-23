# DVERA — CT Verification Skills for C/C++ Coding Agents

> 한국어: [README.ko.md](README.ko.md)

DVERA (Dynamic Verification Agent) brings CT C/C++ verification work into coding agents such as Claude Code, Codex CLI, Cursor, and GitHub Copilot (full list in [Supported coding agents](#supported-coding-agents)). It uses the working context of source code, requirements, build information, source changes, and existing test assets to prepare and request CT verification work.

CT (Controller Tester) is a test automation solution for unit, integration, and code-based testing of mission-critical C/C++ software. It brings together test-environment setup, test design and generation, execution, code-coverage analysis, reporting, and traceability management.

For functional safety projects, the [official CT product page](https://apps.suresofttech.com/ct/) describes unit and integration verification, code coverage, requirements traceability, and an ISO 26262 application example.

DVERA does not replace CT's verification results. The coding agent helps prepare and coordinate verification work; CT performs the analysis, build, test execution, and result aggregation. Generated tests must be reviewed for test intent, data, and expected results, then confirmed with actual execution results and measured coverage.

## What the CT and DVERA workflow adds

| Verification need | CT and DVERA workflow |
|---|---|
| Complex C/C++ environments | Capture compiler, macro, include-path, toolchain, build, and target conditions before analysis. |
| Unit and integration verification | Design and execute tests at function, module, and interface levels, including existing GoogleTest assets where applicable. |
| Reviewable evidence | Connect test intent, execution results, statement/branch/MC/DC coverage, reports, and requirement links for review. |
| Repeated change verification | Re-run affected tests after code changes and review new failures and coverage deltas for regression follow-up. |
| AI-assisted test work | Use code, requirements, and change context to prepare test work, then improve it with CT analysis and measured results. |

## Workflow at a glance

1. Prepare the compiler, macro, include-path, toolchain, and target context for a CT project.
2. Analyze the project and resolve environment or configuration issues through a controlled feedback loop.
3. Generate, execute, and improve unit or integration tests using build, execution, and coverage feedback.
4. Review coverage and results, produce reports, and re-run affected verification after source changes.

The Skills in this repository document that product-connected workflow. They are not standalone replacements for a CT installation.

## Install

In Claude Code:

```text
/plugin marketplace add SuresoftTechnologies/dvera-plugin
/plugin install dvera@suresofttech
```

Or from a terminal:

```text
claude plugin marketplace add SuresoftTechnologies/dvera-plugin
claude plugin install dvera@suresofttech
```

Skills then load as `/dvera:ct-init-project`, `/dvera:ct-test-loop`, and so on. The plugin adds about 620 tokens to every session; each Skill body is read only when that Skill runs.

In OpenCode 2.x, copy each folder under this repository's `skills/` into OpenCode's global
Skills folder, `~/.config/opencode/skills/` (on Windows, `%USERPROFILE%\.config\opencode\skills\`).
If `OPENCODE_CONFIG_DIR` is set, use `$OPENCODE_CONFIG_DIR/skills/`; otherwise, if
`XDG_CONFIG_HOME` is set, use `$XDG_CONFIG_HOME/opencode/skills/`. Skills then load by name,
such as `ct-init-project`. To add the MCP tools as well, see [MCP tools](#mcp-tools).

For other coding agents (Codex CLI, Cursor, GitHub Copilot, Gemini CLI and more), the
[`skills` CLI](https://github.com/vercel-labs/skills) installs the Skills into the agent you choose:

```text
npx skills add SuresoftTechnologies/dvera-plugin
```

Product-backed actions need a deployed CT environment. Without one, a Skill stops at its installation check and shows how to reach product support.

## Example requests

Examples based on the CT user guide. Naming CT in the request helps the agent pick these Skills. Responses can vary with the AI model and conversation context; if the result differs from what you expect, rephrase the request with more detail and retry.

| Request | Skill |
|---|---|
| `Create a CT project and start verification.` | `ct-init-project` |
| `Run tests in CT.` | `ct-init-project` |
| `Generate CT tests for the calculate_checksum function.` | `ct-test-loop` |
| `Find functions without tests in the CT project and generate tests for them.` | `ct-test-loop` |
| `Rerun the CT tests and report regressions.` | `ct-regression` |
| `Open CT.` | `ct-open` |

## Skills

All Skills require a deployed CT environment for their product-backed actions and stop with an installation notice when none is found.

| Skill | CT workflow stage |
|---|---|
| `ct-init-project` | Start or prepare a CT verification project. |
| `ct-extract-macro` | Capture target compiler macros and build-environment facts. |
| `ct-make-conf` | Prepare the analysis configuration for the selected toolchain. |
| `ct-setup-project` | Create the CT project and apply build inputs. |
| `ct-analysis-loop` | Analyze the project and resolve configuration or toolchain issues. |
| `ct-test-loop` | Generate, run, and improve tests. |
| `ct-kb-update` | Record verified workflow observations after a completed CT run. |
| `ct-regression` | Re-run existing tests after a code change and review deltas. |
| `ct-self-healing` | Run regression evidence collection and identify CT Self-Healing review candidates. |
| `ct-run-gtest` | Re-run GoogleTest assets registered in CT and review results and coverage. |
| `ct-req-to-test` | Generate and execute a CT AI test from approved requirements. |
| `ct-report` | Export execution and coverage evidence. |
| `ct-open` | Open the CT project for visual inspection. |
| `ct-orchestrator` | Resume the appropriate stage of an in-progress verification workflow. |

## Product-backed workflow

DVERA works with a deployed CT and DVERA environment. This repository documents the verification workflow and ships an MCP server that forwards tool calls to a local CT installation, but does not include the CT runtime or product installation.

Without the deployed environment, users can inspect this repository's documented workflow, but a Skill that needs CT actions stops at its installation check. It must not claim that CT analysis, execution, coverage measurement, or reporting has occurred.

## MCP tools

Give the agent CT's verification tools directly. With the MCP server
(`scripts/dvera-mcp.py`) connected, it can create the project, run analysis, generate and
execute tests, and read coverage back without leaving the conversation - the same tools CT
exposes to its own agent. Calls go to CT's `ct_tool.py` entry point, and the server keeps no
process of its own between them.

Connect it in one of two ways.

**Point an MCP client at the interpreter CT already ships** - no extra install:

```json
{
  "mcpServers": {
    "dvera": {
      "command": "C:/Program Files/Suresoft/CT 2026/python/python.exe",
      "args": ["/path/to/dvera-plugin/scripts/dvera-mcp.py"]
    }
  }
}
```

On Linux the interpreter is at `<CT install>/python/python3`. Any Python 3.8 or later works
if you would rather use your own. Replace the script path with wherever this repository
sits: clone it, or use the copy the plugin manager installed (`claude plugin list` shows
where plugins live). The server takes the source directory from the client's working
directory, so run the client from the project you want to verify.

**Or install the bundle** from this repository's releases: download `dvera-mcp.mcpb` and
open it with a client that installs MCP bundles. It resolves its own Python, so nothing has
to be installed first.

Set `CT_HOME` if CT is installed outside the default location. The server is safe to leave
configured on any machine: it starts either way, and without CT it offers a single tool,
`dvera_check_environment`, which reports what is missing and what to do about it. That tool
is also there when CT is - run it first whenever the verification tools do not appear.

## Supported coding agents

The [CT 2026.06 user guide](https://www.manula.com/manuals/codescroll/controller-tester-user-guides/2026.06/en/topic/dvera) lists these coding agents as supported by DVERA:

| Coding agent | Notes |
|---|---|
| Claude Code | |
| Codex CLI | |
| Cursor | v2.4 and later |
| Gemini CLI | |
| GitHub Copilot | |
| Windsurf | |

The list is current as of June 2026. Each agent's subscription and licensing terms are set by its provider. See [Install](#install) for how to add the Skills to each agent.

## Requirements for product-backed verification

- CT 2026.06 or later
- A valid CT license
- A supported C/C++ build and target environment
- DVERA integration supplied as part of the deployed CT environment

For a product demo, purchase, or deployment consultation, contact [bizcenter@suresofttech.com](mailto:bizcenter@suresofttech.com).

## Run CT from the command line and CI

CT includes a command-line tool, `csc` (`csc.exe` on Windows), that a CI job or a coding agent can call
directly. The commands below come from the public CT 2026.06 manual; `csc --help` lists every command.

```sh
# Create a project, analyze, generate and run tests, and generate reports as configured in CLI.ini
csc.exe -e -w "<workspace path>" --ini -O "<CLI.ini file path>"

# Run the configured operations of an existing project
csc.exe -e -w "<workspace path>" -p "<project name>"

# Export the project execution report to an output folder
csc.exe -r -w "<workspace path>" -p "<project name>" -o "<output path>"
# Optional: add --cfg (control flow graph images) and --metric (metric report) to the command above
```

- Create a default CLI.ini in CT with [Project] > [Generate command line interface INI file]
  ([Create Projects and Execute Tests with CLI](https://www.manula.com/manuals/codescroll/controller-tester/2026.06/en/topic/cli-project-execution)).
- More CLI pages: [Export Analysis Information and VPES Data with CLI](https://www.manula.com/manuals/codescroll/controller-tester/2026.06/en/topic/cli-export-vpes),
  [Configure Environment with CLI](https://www.manula.com/manuals/codescroll/controller-tester/2026.06/en/topic/preferences-cli), [Automation (CI/CD)](https://www.manula.com/manuals/codescroll/controller-tester/2026.06/en/topic/ci-cd).
- Jenkins: the CT Jenkins plugin adds a CT test execution build step
  ([CT Jenkins plugin Usage Guide](https://www.manula.com/manuals/codescroll/controller-tester-user-guides/2026.06/en/topic/jenkins-plugin)). The user guides cover Windows and Linux CT
  with Windows and Linux Jenkins, for example [Connect Linux CT 2026.06 to Linux Jenkins](https://www.manula.com/manuals/codescroll/controller-tester-user-guides/2026.06/en/topic/linux-ct-linux-jenkins).

## Privacy Policy

The MCP server in this repository runs entirely on your machine.

- It makes no network call of its own and has no telemetry or analytics. CT can send data to an
  AI service when AI test generation is used; see below.
- Tool arguments are passed to the CT installation on the same machine, and CT's response is
  returned to your MCP client. Nothing is written outside CT's own workspace.
- It stores no credentials and reads no files beyond the CT installation directory and the
  paths a tool call names.
- Anything CT itself records - workspaces, analysis output, reports - is governed by CT's own
  handling of that data, not by this repository.

The Skills are documentation: they carry no code that runs on your machine.

When an agent follows the Skills, it runs local commands on your machine: the `ct_tool.py`
CLI and helper scripts that ship with your CT installation, your project's C/C++ compiler (to
read its default macros), and short Python helpers that write JSON payloads. The Skills read
your source tree and the CT installation directory, and write session state (`state.json`,
`compiler_info.json`, temporary JSON files) under the CT workspace and the system temp
directory. CT may keep a local helper process running between calls; it exits on its own when
idle.

**AI test generation sends source code to the AI service configured in CT.** `ct-test-loop` and
`ct-req-to-test`, and the `ct_ai_generate_test` tool of the MCP server, use CT's AI test
generation.

- **Who runs it:** the service you or your administrator chose in CT's [ALIRA AI] preferences -
  LiteLLM, OpenAI, Azure OpenAI, Anthropic, or Google. This plugin neither provides nor selects it.
- **Where it runs:** wherever that service is. It can be on another machine in your network, for
  example a LiteLLM gateway, or a third-party cloud service.
- **What is sent:** the target function's source code and related declarations (types, global
  variables, called functions), the test specifications you approved, and, while the tests are
  corrected and improved, the generated test code, compiler messages, and coverage results.

The Skills tell you this and ask before the first use. The coding agent you use sends its own conversation to its AI provider, as
described in [PRIVACY.md](PRIVACY.md).

The full policy is in [PRIVACY.md](PRIVACY.md). Questions about data handling in the CT
product itself go to
[bizcenter@suresofttech.com](mailto:bizcenter@suresofttech.com).

## License and trademarks

This repository is licensed under the [MIT License](LICENSE). The license covers everything in this repository - the documentation, the Skill files, and the MCP server source. It does not cover CT itself: CT and DVERA are Suresoft Technologies products, and no product functionality or product licence is granted by this repository.

GoogleTest is a trademark of Google LLC. This repository is not affiliated with, sponsored by, or endorsed by Google. Other product names may be trademarks of their respective owners.
