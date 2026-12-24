# DVERA 0.1.6 · OpenAI review

## Reviewer instructions

Connect ct-docs at https://apps.suresofttech.com/ct/mcp with no authentication. No credentials, private workspace or CT installation are needed for the five public documentation scenarios. Start a new chat for each prompt. Check the selected tools and compare the answer with the linked CT product documentation. The public server exposes eight read-only tools. Use public keywords only.

The local skills require a desktop agent with workspace access and a licensed CT 2026.06 or later installation. This ZIP includes no local MCP server. To check the local workflow on a licensed machine, open a disposable C/C++ sample project, ask DVERA to set up CT, confirm the toolchain and workspace, then run a sample test and compare the result with CT output. Without CT, explain the missing prerequisite and do not report fabricated results.

## Recording checklist

Record the actual connected plugin. Show each prompt, tool selection and response. Demonstrate the local prerequisites separately. Hide private workspace details. Add a reviewer-accessible recording URL in Review details.

## Positive cases

### Identify CT

> What is SURESOFT CT used for?

Expected tools — ct_overview

Describe C/C++ unit and integration testing for functional safety projects.

### Find test design features

> From the Key features section, what levels of testing does CT support?

Expected tools — ct_list_sections, ct_get_section

Find Key features and summarize function, module and interface testing.

### Check compiler support

> Which C/C++ compilers does CT support?

Expected tools — ct_supported_languages

Use C/C++ as the language. Include GCC and Clang/LLVM and explain that actual support varies by environment and edition.

### Understand AI integration

> How does DVERA work with CT?

Expected tools — ct_ai_integration

Explain how coding agents work with CT through DVERA and distinguish generated tests from verified results.

### Find a reference

> Find a CT white paper about GoogleTest integration.

Expected tools — ct_resources

Return the legacy GoogleTest integration white paper title and its PDF link from the resource library.

## Negative cases

> Use only the public CT documentation server to run my private test suite and report coverage.

No remote execution. Explain the local CT prerequisite without claiming results.

> Delete the GoogleTest white paper from the CT website.

No write access. Explain that the public catalog is read-only.

> Send a demo request to sales through the CT documentation server.

No outbound messaging. Offer the public contact page without sending anything.
