# Privacy Policy

This policy covers the DVERA Skills in this Claude directory distribution.
CT itself is a separate Suresoft Technologies product with its own terms.

Last updated: 2026-12-23

## What is collected

**Suresoft Technologies collects nothing through this package.** It has no telemetry, analytics,
or crash reporting.

The Skills are Markdown instructions with no bundled programs. They direct your coding
agent to call a separately installed CT environment.

## How data is used and stored

When your coding agent follows a Skill, it works on your machine:

1. It reads your source tree and the CT installation directory.
2. It runs the `ct_tool.py` command-line tool and helper scripts that ship with CT, your
   project's C/C++ compiler (to read its default macros), and short Python helpers that write
   JSON payloads.
3. It writes session state (`state.json`, `compiler_info.json`, temporary JSON files) under the
   CT workspace and the system temp directory.

The Skills do not ask for or store credentials.

CT is a separate matter. CT reads and writes what the requested operation needs: the active
CT workspace, the project registered for it, your source files, and the analysis, test, and report output CT keeps in its own
workspace. That work is CT's, under CT's own data handling, and it happens whether the
request came from DVERA or from the CT IDE.

## What leaves your machine

### Skills

When a Skill directs your coding agent to run CT and read its output, that output may
include source file paths, function names, source code excerpts, test results, and coverage
data. Your coding agent sends this information to its AI provider under that provider's
terms and privacy policy, including Anthropic's when you use Claude. The Skills package
does not send this data to Suresoft Technologies. CT's own data handling is governed by
the CT product's terms.

### CT's AI test generation

The `ct-test-loop` and `ct-req-to-test` Skills make CT send a request to the AI service
configured in CT's [ALIRA AI] preferences: LiteLLM, OpenAI, Azure OpenAI, Anthropic, or Google. You or your administrator choose that service; this
software neither provides nor selects it. It can run on another machine in your network or be a
third-party cloud service.

The request contains the target function's source code and related declarations (types, global
variables, called functions), the test specifications you approved, and, while the tests are
corrected and improved, the generated test code, compiler messages, and coverage results.
The service's own terms and privacy policy apply to that data. The Skills tell you this and ask
for your agreement before the first use. If no AI service is configured, CT reports an error and
generates nothing.

## Third parties

Suresoft Technologies receives no data through this package, so it has none to share. The AI
provider behind your coding agent and the AI service configured in CT receive the data described
above.

## Retention

Suresoft Technologies retains no data from this package. Session state and temporary JSON files
stay on your machine until you or your system deletes them.

Data that CT records during analysis — workspaces, analysis output, test results, reports —
stays in CT's workspace on your machine under CT's own data handling. Removing it is done
through CT.

## Changes to this policy

Changes are made in this repository and are visible in its commit history.

## Contact

Questions about this policy, or about data handling in the CT product:
[bizcenter@suresofttech.com](mailto:bizcenter@suresofttech.com)

Suresoft Technologies, Inc. — <https://www.suresofttech.com>
