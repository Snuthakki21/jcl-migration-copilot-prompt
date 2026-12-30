# Verification checklist

[Return to the quick start](../README.md) · [Read the complete scenarios](../JCL-Migration-Copilot-Prompt.md)

These are acceptance criteria for the tools built with the prompt. Record measured results separately. Each test needs a fixture version, exact command, expected output, observed output, status and a private evidence location.

## First explorer check

The [sample](../examples/master-flow.txt) has one upstream job, UP01, and two downstream jobs, PAY02 and RPT03. Open UP01 and follow both links. Search for PAY02 and return to the full flow. Expect three job candidates and two directed dependencies. No program source, file contract, schedule or execution history is provided.

A useful job-level note would say that the diagram lists UP01 before PAY02, that UP01's source is missing, and that its JCL or a file contract would help establish what it provides. A run record would be needed to establish completion. The sample alone cannot establish a file name.

## Acceptance scenarios

| ID | Evidence to require |
| --- | --- |
| T01 | Distinguish job nodes from notes and files. Keep upstream gaps visible when downstream code arrives. |
| T02 | Parse a shared procedure once, preserve two DD overrides and verify both branches of a return-code condition. |
| T03 | Follow a COBOL field through a copybook and host variable. Change a boundary condition and check the result. Remove the copybook and verify the gap. |
| T04 | Distinguish a utility copy from a move. Verify the filtered records and an unsupported exit. |
| T05 | Link one missing-source request to 100 affected jobs and avoid repeated lookups. |
| T06 | Resolve 4 of 20 keys locally, send 16 to two simulated CLI batches, then send only the remaining 8 to one simulated Db2 batch. |
| T07 | Check 20 shared definitions, 40 effective behaviors and 1,000 caller bindings on a synthetic workload. Include smaller and larger inventories. |
| T08 | Compare cold, warm and resumed outputs. Change one shared source and verify that unrelated work stays cached. |
| T09 | Check expected totals of 9.15 and 4.00, one reject and an aggregate of 13.15. Introduce an incorrect total and require failure. |
| T10 | Exercise malformed input, missing contracts, unsafe actions, cycles and dummy secrets. |
| T11 | Exercise the rendered UI, evidence links, schedule filters, wave assignments and exports. |

## Reporting rules

Keep real source analysis, synthetic tests, simulated adapters, live reads and target execution separate. A skipped test is not a pass. Syntax checks alone cannot establish behavioral equivalence. Require independent expected results and an approved isolated comparison before release.

The prompt draws on [Lauren Tan’s verification practices](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine), [Matt Pocock’s test-first workflow](https://www.aihero.dev/skill-test-driven-development-claude-code) and [Alfonso Graziano’s evaluation examples](https://ai.engineer/talks/aHhB3sjGjkI-agents-building-agents).
