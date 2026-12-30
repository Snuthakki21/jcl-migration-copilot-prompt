# JCL migration with GitHub Copilot

Use this [Markdown prompt](JCL-Migration-Copilot-Prompt.md) to guide GitHub Copilot through building a local tool for exploring mainframe batch jobs, tracing JCL and COBOL, and preparing PL/SQL migrations.

**This repository contains the prompt, instructions and a synthetic job flow.** The parser, explorer and converter are deliverables for Copilot to build. The acceptance scenarios describe expected results. No migration benchmark has been run here.

## Try it with three jobs

1. Create a **separate, private working folder** on your computer. Keep real source code, presentations, settings and generated reports out of this public repository.
2. Save [JCL-Migration-Copilot-Prompt.md](JCL-Migration-Copilot-Prompt.md) and [master-flow.txt](examples/master-flow.txt) in that folder. On GitHub, open each file and use **Download raw file**. Keep the flow as plain text.
3. Open the folder in VS Code. Start a new GitHub Copilot chat with the built-in **Agent**, **Interactive** mode and **Manual permissions** where available. Attach the Markdown file.
4. Send this message.

```text
Read the attached prompt in full. This is a new project.
Ask only the two opening questions in order, then wait for my answers.
Do not run tools or change files yet.
```

Copilot should ask for the schedule PowerPoint file and the single project folder containing both the Zowe CLI integration and the Db2 MCP server. For this example, reply with the following.

```text
1. LATER
2. LATER
```

Review the proposed changes and approve **phase A only**. The first explorer should show three job candidates, two job-to-job dependencies and no source-verified jobs. A diagram arrow alone does not establish that a job ran or wrote a particular file.

## What the prompt asks Copilot to build

| Phase | Deliverable | Evidence to inspect |
| --- | --- | --- |
| A | Offline HTML explorer | Counts, clickable dependencies and visible gaps |
| B | Shared JCL and COBOL analysis | Source locations, per-job bindings and utility callers |
| C | Zowe CLI and Db2 MCP integration | File manifest, offline tests and bounded lookup preview |
| D | PL/SQL review package and migration plan | Supported transformations, blocked actions and wave prerequisites |
| E | Verification report | Expected versus actual outcomes, failed and skipped checks |

Copilot writes and tests the tools. The proposed runtime uses deterministic code, cached analysis and batched lookups with no per-job model calls. Discover the actual inventory from the inputs. The 1,000-job example is a generated stress case only.

## Documentation

- [Setup, permissions and phase approvals](docs/SETUP.md)
- [Acceptance tests and evidence checklist](docs/VERIFICATION.md)
- [Full implementation prompt](JCL-Migration-Copilot-Prompt.md)

## Keep project data private

Use only approved data and accounts. Never post credentials, internal paths, hostnames, logs, screenshots, JCL, COBOL, schedules or database extracts in public issues or commits. A local folder and Git ignore rules cannot guarantee that selected context stays off a model service. Use synthetic examples when reporting problems.

The prompt mentions CBW and PLCL as project-specific terms. Supply applicable definitions or leave them unresolved. The example requires neither. No live access or database execution is needed to start.
