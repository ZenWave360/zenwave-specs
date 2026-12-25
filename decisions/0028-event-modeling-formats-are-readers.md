# 0028. Event Modeling formats are readers of our own model

**Status:** accepted by the owner, 2026-12-25.

**Context.** Processes driven by a person are written in Event Modeling. No text format is a standard yet: Emlang, the one we use first, is eleven months old and has one main author.

**Decision.** ZenWave has its own small intermediate model. Each format is a reader that fills it and keeps the place of everything in the original text. The checks use only the model ([EM-R1 to EM-R3](../flows/event-modeling.md#em-r1)). It all lives in one new module of dsl-kotlin, `dsl-eventmodeling`. zenwave-sdk and zenwave-lsp only call it.

**Why a module.** `dsl-kotlin` does not read YAML, and everyone who parses a ZDL would carry it. New formats go in the same module, not in one each: every published module adds files to Maven Central, where we have a limit.

**Rejected.** Checking Emlang directly: changing the format would mean rewriting the checks.

**Not now, and not ruled out** (owner, 2026-12-25). A compact ZenWave language of our own: one more to maintain, for something a small YAML already says. It would be one more reader. So would any other format that gains traction.

**Changed the same day** (owner). Mermaid is the main format and Emlang the second. It is drawn wherever Mermaid is, lives inside the documentation as a fence, states flows and tells automations apart. The model needed no change to read it.
