# Set up a private Copilot workspace

[Return to the quick start](../README.md) · [Open the prompt](../JCL-Migration-Copilot-Prompt.md) · [Check the results](VERIFICATION.md)

## Before starting

Save the prompt and a single master flow text file in a dedicated private folder. Start with the [synthetic flow](../examples/master-flow.txt) or use an approved Mermaid flow in a separate work project. Do not run the build inside a public checkout. The prompt instructs Copilot to keep the generated solution local.

In VS Code choose **File > Open Folder**, open Chat and start a new session. Select the built-in Agent with Interactive mode and Manual permissions when available. Drag the Markdown file into Chat. Start with the [opening message](../README.md#try-it-with-three-jobs).

Use an approved coding model with normal context and medium effort. Consider higher effort for ambiguous data lineage, COBOL conditions or conversion errors. Compare elapsed time, tool calls, reported credits and test outcomes on the same fixture before changing settings permanently.

## Supply only the requested locations

- **Schedule** is the path to the PowerPoint file, including its extension.
- **Shared solution** is the folder containing the existing Zowe CLI integration and Db2 MCP server. Supply the project root once. Never paste environment settings, passwords or profile contents.
- **LATER** is a valid answer for either input. Use it for both when trying the sample. The prompt requests a legacy source location later if the folder is missing.

Providing a path does not grant access to it. If access is denied, defer that input and keep offline work moving. Do not weaken organization controls or grant broad access to a home directory.

## Approve one phase at a time

Review the current changes and the evidence before sending each message. Adapt LATER when a private input becomes available.

### A. Render the flow

```text
Approve A only. Preserve the original text and build the offline explorer.
Ask before any installation. Show the open command, job counts and a
working dependency link. Stop before B.
```

### B. Verify the parser

```text
Approve B offline. Legacy source location is LATER.
Use separate fixtures. Show a JCL-to-COBOL field trace, a shared utility
and an incomplete upstream dependency. Stop before C.
```

### C. Review integrations

```text
Approve C for offline adapter tests and read-only discovery of the approved
shared project if available. Show the proposed file manifest. Stop before
copying, transferring settings, launching MCP or requesting live access.
```

Review each source and destination. Prefer references to existing secure credential storage. Only approve a local settings transfer if authorized and necessary. Do not expose secret values through Copilot. Review a dry run with the exact keys, approved read-only scope and request limits before considering a live lookup. Keep real host access disabled for the sample.

### D. Review conversions and waves

```text
Approve D. Target details, mappings and CBW contracts are LATER.
Use fixtures for PL/SQL examples. Keep unsupported actions visible.
Show the first proposed wave. Do not execute generated SQL.
```

Confirm the target engine and schema independently. A source Db2 catalog does not specify an Oracle target. Preserve non-SQL actions and withhold incomplete conversions from executable packages.

### E. Verify and resume

```text
Approve E offline. Rerun all applicable tests and compare results with
independent expectations. List skips and failures with evidence paths.
```

Use the [verification checklist](VERIFICATION.md). For a new session, attach the original prompt and a sanitized local checkpoint, then send the following.

```text
RESUME. Confirm the folder, last verified phase and next pending decision.
Keep live access disabled. Read only the evidence required for that step.
```

## If Copilot requests permission repeatedly

Inspect the exact command, folder, target and effect. Choose Allow Once for a scoped action you understand. A one-time approval may lead to another prompt. A policy denial, inaccessible file, missing executable and remote authentication failure require different remedies. Ask for the sanitized error and the operation that failed before changing any settings. Escalate managed restrictions through the appropriate administrator.

Further reading includes [VS Code approvals](https://code.visualstudio.com/docs/agents/run/approvals), [context management](https://docs.github.com/en/copilot/concepts/prompting-and-context/context-management) and [Zowe credential storage](https://docs.zowe.org/stable/user-guide/cli-configure-cli-on-os-where-scs-unavailable/).
