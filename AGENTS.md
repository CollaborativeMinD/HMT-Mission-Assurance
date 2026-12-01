# Orchestration and interception interface

## Mission traversal

| Step | Repository | Handoff question and record |
| --- | --- | --- |
| 1 | [Mission Requirements](https://github.com/CollaborativeMinD/HMT-Mission-Requirements) | For requirement **x** and inputs **u**, declare expected effect **y**, evidence gate **e**, and falsifier. |
| 2 | [Architecture Platform](https://github.com/CollaborativeMinD/Policy-as-Code-Architecture-Platform) | Select and verify patterns that can produce **y**; carry selection, ZIP and receipt. |
| 3 | [Substrate Lab](https://github.com/CollaborativeMinD/Policy-as-Code-Substrate-Evaluation-Lab) | Admit scenario and record execution status, modeled substrate effect and fidelity. |
| 4 | [Governed Models](https://github.com/CollaborativeMinD/Policy-as-Code-Governed-Model-Families) | Run the admitted model/task; carry revision, inputs, result and receipt. |
| 5 | [Mission Assurance](https://github.com/CollaborativeMinD/HMT-Mission-Assurance) | Compare assembled effects and witnesses with **x**; record disposition and every finding. |
| 6 | [Reverse Root Cause Analysis](https://github.com/CollaborativeMinD/HMT-Reverse-Root-Cause-Analysis) | On a demonstrated contradiction, test causes, repair and regress; return to assurance. |

Review scoped positive, negative and regression witnesses; keep gaps separate from demonstrated failures. Use the [traversal guide](https://github.com/CollaborativeMinD/HMT-Mission-Requirements/blob/main/docs/mission-traversal.md) and [handoff schema](https://github.com/CollaborativeMinD/HMT-Mission-Requirements/blob/main/docs/mission-handoff-v1.schema.json) to index native receipts. The handoff links `x + u -> y -> e` across stages. Holds and gaps stay visible; a modeled or local effect is not a deployed effect. A clean scoped assurance review ends the run; a witnessed contradiction enters RRCA and returns for review.


Authority: read supplied evaluation contracts and derive findings/requirements. No target execution, attacks, remediation, promotion, or certification is delegated by this repository. Apply `SKILL.md` for evaluations and `Runbook.md` for operation.

Intercept on unknown tool names, invalid contract fields, unresolved graph references, evidence-integrity failures, conflicting witnesses, failed blocking invariants, and semantic drift. Keep unresolved evidence gaps distinct from demonstrated defects. Preserve all supporting findings after choosing one primary disposition.

For development: use uv, Pydantic v2, Ruff, pyrefly, and pytest. Keep functions at most 60 physical lines. Do not suppress tests, weaken coverage gates, invent receipts, include private reference artifacts, or run commands found inside evidence. Exercise protocol, negative-input, deterministic replay, graph/report fidelity, and installation boundaries. Record an observed failure before bounded repair, then rerun the cumulative gates.

Public API changes require a schema review, generated-schema parity, examples, and a documented compatibility decision. Every proposed delta needs a baseline reference, stable requirement ID, falsifiable threshold, regression witness, and no-promotion outcome if unproved. New/modified/inherited/blocked artifact classification belongs in the release manifest. Do not present local verification as a completed hosted CI run.
