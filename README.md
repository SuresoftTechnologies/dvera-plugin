# DVERA — CT Verification Skills for C/C++ Coding Agents

> 한국어: [README.ko.md](README.ko.md)

DVERA (Dynamic Verification Agent) brings CT C/C++ verification work into coding agents such as Claude Code, Codex CLI, Cursor, and GitHub Copilot. It uses the working context of source code, requirements, build information, source changes, and existing test assets to prepare and request CT verification work.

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

## Claude directory package

This package contains the DVERA Skills only: Markdown instructions, with no programs, hooks, or
servers. The Skills run the command-line tool (`ct_tool.py`) that ships with your CT installation.
Names such as `ct_analyze` in the Skills are operations of that tool. Product-backed actions
require a separately installed CT environment and a valid CT license.

## Install

Install DVERA from Claude's plugin directory.

Skills then load as `/dvera:ct-init-project`, `/dvera:ct-test-loop`, and so on. The plugin adds about 620 tokens to every session; each Skill body is read only when that Skill runs.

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

DVERA works with a deployed CT and DVERA environment. This Claude directory distribution documents the verification workflow and contains the Skills. CT and its runtime are installed separately.

Without the deployed environment, users can inspect this repository's documented workflow, but a Skill that needs CT actions stops at its installation check. It must not claim that CT analysis, execution, coverage measurement, or reporting has occurred.

## Requirements for product-backed verification

- CT 2026.06 or later
- A valid CT license
- A supported C/C++ build and target environment
- DVERA integration supplied as part of the deployed CT environment

For a product demo, purchase, or deployment consultation, contact [bizcenter@suresofttech.com](mailto:bizcenter@suresofttech.com).

## Privacy Policy

The Skills are Markdown instructions with no bundled programs; they direct your agent
to call the separately installed CT. When your agent reads CT output, it may send source
paths, function names, source code excerpts, test results, and coverage data to its AI
provider under that provider's terms and privacy policy. The Skills package does not send
this data to Suresoft Technologies.

When an agent follows the Skills, it runs local commands on your machine: the `ct_tool.py`
CLI and helper scripts that ship with your CT installation, your project's C/C++ compiler (to
read its default macros), and short Python helpers that write JSON payloads. The Skills read
your source tree and the CT installation directory, and write session state (`state.json`,
`compiler_info.json`, temporary JSON files) under the CT workspace and the system temp
directory. CT may keep a local helper process running between calls; it exits on its own when
idle.

**AI test generation sends source code to the AI service configured in CT.** `ct-test-loop` and
`ct-req-to-test` use CT's AI test generation.

- **Who runs it:** the service you or your administrator chose in CT's [ALIRA AI] preferences -
  LiteLLM, OpenAI, Azure OpenAI, Anthropic, or Google. This plugin neither provides nor selects it.
- **Where it runs:** wherever that service is. It can be on another machine in your network, for
  example a LiteLLM gateway, or a third-party cloud service.
- **What is sent:** the target function's source code and related declarations (types, global
  variables, called functions), the test specifications you approved, and, while the tests are
  corrected and improved, the generated test code, compiler messages, and coverage results.

The Skills tell you this and ask before the first use. The coding agent you use sends its own
conversation to its AI provider, as described in [PRIVACY.md](PRIVACY.md).

The full policy is in [PRIVACY.md](PRIVACY.md). Questions about data handling in the CT
product itself go to
[bizcenter@suresofttech.com](mailto:bizcenter@suresofttech.com).

## License and trademarks

This repository is licensed under the [MIT License](LICENSE). In this package the license covers the documentation and the Skill files. It does not cover CT itself: CT and DVERA are Suresoft Technologies products, and no product functionality or product licence is granted by this repository.

GoogleTest is a trademark of Google LLC. This repository is not affiliated with, sponsored by, or endorsed by Google. Other product names may be trademarks of their respective owners.
