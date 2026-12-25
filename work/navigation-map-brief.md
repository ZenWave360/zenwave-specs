# Navigation map: brief for the design session

**Status:** idea of the owner, 2026-12-25, not designed and not scheduled. Tasks: [backlog](backlog.md#navigation-map). The original text is at the end, as it came from another conversation. What is before it compares it with what exists; where the two differ, nothing is decided.

## The idea in short

From the event models and the ZDLs, derive the map of the screens of a system: which screen shows what, which commands start there, and where each result leads. For a person, a page to click through, with a simple drawing of each screen. For an agent, the same graph as JSON. Nobody edits it by hand.

A real case to test it: `docs/ui-screens.md` of Pista Aberta is that map written by hand.

## What exists already

| Part of the idea | Today |
| --- | --- |
| Reading event models into one model | Mermaid and Emlang ([EM-R1](../flows/event-modeling.md#em-r1), [EM-R17](../flows/event-modeling.md#em-r17)) |
| Which screen shows a view and starts a command | the flows view → screen → command of the event model |
| Matching names with the ZDL | [EM-R6 to EM-R9](../flows/event-modeling.md#em-r6) |
| Where a command leads when it goes well or fails | `@ui(onSuccess, onFailure)` and its defaults ([UI navigation](../roadmap/ui-navigation.md)), read only by the example template sets |
| Screens and their fields | the list, detail and form pages that those template sets derive from a service, an input and `@widget` |
| Several contexts in one journey | each name carries its module |
| A step with a saga behind it | found through the ZFL, without a mark ([EM-R13](../flows/event-modeling.md#em-r13)) |
| A page made from the specs, in VS Code and as HTML | the [dossier](../flows/dossier.md), a page of the vistas |

What is missing: the graph itself, its checks, the drawing of a screen and the page to click through.

## Where the idea and our decisions differ

| The idea | Today | To decide |
| --- | --- | --- |
| Arrows must be written; those that Mermaid infers are not used | We read the arrows that Mermaid draws, and warn when an event has no command behind it ([EM-R17](../flows/event-modeling.md#em-r17)) | whether to ask for written arrows, in the method or in the linter |
| A command line first, with several subcommands | Terminal checks go through zenwave-sdk only (FX-D18, owner, 2026-12-25) | whether the graph is an output of an SDK plugin |
| TEML as a third format | No reader planned | nothing until someone needs it |
| New annotations: entry point, guard, back | `@ui` is an experiment of the template sets, not part of the language | any new syntax needs the owner's approval |
| Marks for saga steps | Not needed: the ZFL says it | nothing |

## Questions for the design session

- **NAV-Q1. Which name does a screen have?** The event model says `Citizen.FreeSlots`; the UI pages are `bookingsList` and `bookingDetails`. One has to lead to the other, or both have to be the same.
- **NAV-Q2. Who wins** when the event model and `@ui(onSuccess, onFailure)` lead to different screens? Is it an error?
- **NAV-Q3. Does it need `@ui`?** A project without a generated UI also has screens, in its event models.
- **NAV-Q4. What can be derived of what moves without a command**: tabs, back, from a list to a detail?
- **NAV-Q5. Is it a page of its own or a part of the dossier?**
- **NAV-Q6. How far do the drawings of the screens go** before they compete with a design tool?

## A first cut

The graph and its checks, as JSON and as a Mermaid diagram, tried on Pista Aberta against its `ui-screens.md`. The drawings and the page to click through come only if that graph says something that the people did not know.

## The original text

## Spec-Driven Design Pipeline: Event Modeling, ZDL and a Derived Navigation Map

### Purpose

This is a spec-first workflow ("DDD as Code") in which interactive user journeys are modeled as text, tied to bounded-context models in ZDL, and verified through an executable verification contract. Everything is specified before implementation. A deterministic parser cross-references the artifacts and derives a navigable map of screens, wireframes and transitions, for humans and for agents.

### Pipeline

1. **Use cases.** Short prose, each with a stable ID.
2. **User journeys with Event Modeling.** Each journey is a sequence of what the user sees and does: screen, command, event and, where relevant, read model. Authoring formats supported through a shared intermediate representation (IR):
   - Mermaid event modeling diagrams, embedded as islands in Markdown.
   - Emlang (YAML).
   - TEML (YAML).
3. **Bounded contexts in ZDL (ZenWave).** Aggregates, entities, services, commands, domain events and API documentation (REST and AsyncAPI). Service commands carry inputs, outputs and events. Annotated as UI, each command becomes a controller with an input screen plus success and error screens. The input and output fields give field names, stable UIDs, stable controllers and i18n keys. ZDL is not a layout or navigation language. ZFL is a larger companion language and is out of scope here.
4. **Verification contract.** Natural-language verifiable properties, each with the verification technique and the evidence required. From it, derive an executable verification contract (Citrus, language-independent YAML) covering HTTP APIs, web pages, Kafka, JMS and email. Derive property-based tests (implementation-language dependent) and mutation testing as well.
5. **Implementation and report.** The implementer builds against the specs and runs the executable contract. A report lets a human check that all checks passed and the evidence exists.

### Key design decisions

- **Single source of truth per concern.** Journeys hold flow, ZDL holds data and screens, and the verification contract holds test examples. Examples are not duplicated in the journeys.
- **Explicit relations.** Journey diagrams must declare relations explicitly instead of relying on Mermaid's inferred ones. The Mermaid event modeling diagram is a beta type, so the parser should not depend on its implicit semantics.
- **Stable identifiers throughout.** Use case ID, journey step, ZDL command or event, screen UID, contract property and evidence share names or IDs so traceability can be checked mechanically.
- **Derived artifacts are never edited by hand.** Wireframes, the navigation graph and the HTML map are regenerated from the sources.

### Navigation and wireframe map

- **Derived graph.** Nodes are screens (from ZDL controllers) and edges are transitions (from journeys plus ZDL success and error outcomes). Global navigation is the union of all journeys.
- **Declared exceptions.** Only what cannot be derived is declared: entry points, guards and navigation without a command (back, tabs, list to detail), as minimal annotations.
- **Saga steps.** Journey steps that look atomic but span several bounded contexts (sagas or other distributed patterns) are explicitly marked, so the contract tests compensations and partial failures.
- **Wireframes.** Low-fidelity wireframes are generated from ZDL fields by an in-house renderer into HTML/SVG. PlantUML Salt or Wire-DSL are optional export formats. If more fidelity is needed, add an optional layout-hints layer kept separate from ZDL.
- **Human view.** A generated HTML or React Flow map shows screen nodes with wireframes. Clicking a node opens an overlay with the wireframe, and its exit buttons (for example Cancel, Save) navigate to the target screen. A "simulate success or error" selector picks the branch. Breadcrumbs and back navigation are included. Unreachable or destination-less exits are shown as disabled. Recorded click paths can seed contract test cases.
- **Agent view.** A stable JSON graph (nodes, edges, references to ZDL and journey steps, parser diagnostics), so agents do not re-interpret the sources each time.

### Deterministic checks (parser)

- ZDL UI commands that appear in no journey.
- Screens with no exit, or with no entry and not marked as an entry point.
- Conflicting transitions for the same screen and outcome.
- Journey names that do not exist in ZDL.
- ZDL outcomes with no defined transition.
- Contract properties pointing to steps that no longer exist.

### Tooling interface

- **CLI first.** Subcommands with JSON output, for example `graph`, `screen <uid>`, `transitions <uid>`, `check` and `trace <id>`, plus a one-page instruction sheet or skill for agents.
- **Thin MCP server later**, only if needed (editors without a shell, sharing across teams), exposing 3 or 4 tools over the same core to limit context cost.

### Backlog candidates

1. Define the IR for event modeling (steps, commands, events, screens, explicit relations) as the common minimum across Mermaid, Emlang and TEML, with optional extensions.
2. Parsers or importers for Mermaid, Emlang and TEML into the IR.
3. Cross-reference with ZDL: name and UID matching, traceability chain, diagnostics.
4. Navigation annotations: entry, guard and back-to, plus saga markers.
5. Wireframe generator from ZDL fields, with optional Salt or Wire-DSL export.
6. Navigation graph emitter: JSON for agents and Mermaid state diagram for Markdown.
7. HTML or React Flow map with wireframe overlay and click-through simulation.
8. CLI with JSON output and an agent instruction sheet; MCP wrapper as a follow-up.
9. Verification contract linkage: properties reference journey steps and ZDL elements, with export of click paths as test seeds.

### Open questions and risks

- Whether ZDL supports queries or read-only screens, since "one command, two screens" does not obviously cover them.
- How to model multiple bounded contexts in TEML or Emlang files, since no first-class context concept was found.
- Format maturity: TEML is beta, Emlang's maturity is unverified, and the Mermaid event modeling type is beta.
- Layout fidelity: ZDL has no layout, so default layouts only validate flow and data.
- Guards and conditional destinations need a declared guard model, or the simulator can only offer manual branch selection.
