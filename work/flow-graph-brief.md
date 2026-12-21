# Brief: seeing and navigating the flow explorer's state graph in VS Code

**Status:** brief for a design conversation, written 2026-12-21 from the owner's request of the same day. **Decided the same day:** [ZFL-X5 to X7](../dsl-kotlin/zfl-language.md#zfl-x5), [FX-R15 to FX-R19](../dsl-kotlin/flow-explorer.md#fx-r15), FX-D7 to FX-D12 and tasks FX/17 to FX/24 in the [backlog](backlog.md); this brief is kept as the record of the questions. The outcome of the conversation goes into [flow-explorer.md](../dsl-kotlin/flow-explorer.md) as new rules (FX-R15 onwards) and into the [backlog](backlog.md), with the owner's decisions recorded as FX-D6 onwards.

## Why

The owner, 2026-12-21, after using the explorer's findings in VS Code:

- The warnings show up on the right lines, but the messages are hard to understand.
- They want a graphical way to see the explored states and reason about them: click a state, press play and step through the messages.
- "We have built a graph for a model checker, but we do not know whether we built it right." The owner does not trust the implementation yet.
- The view has to show **the state of every view member of the flow, and how each command changes it**.

[FX-R11](../dsl-kotlin/flow-explorer.md#fx-r11) left "an interactive view of the state graph" for later, and the explorer's Scope has "drawing the whole state graph and navigating it interactively" under **Out**. This brief opens that work.

## What exists (checked 2026-12-21)

**Explorer** (dsl-kotlin `dsl-kotlin/src/commonMain/kotlin/io/zenwave360/language/zfl/explore/`, 1791 lines). It does a breadth-first search per `start` ([FX-R5](../dsl-kotlin/flow-explorer.md#fx-r5)) and runs checks E1 to E8 ([FX-R6](../dsl-kotlin/flow-explorer.md#fx-r6)). There are 15 semantics switches ([FX-R3](../dsl-kotlin/flow-explorer.md#fx-r3)).

**State** ([FX-R4](../dsl-kotlin/flow-explorer.md#fx-r4)) is control only, with no field values:
- each view member's lifecycle state (`none` before creation, a multiset for `[]` members);
- pending deliveries (event → consuming command);
- pending async calls, armed timers, ends reached and retry counters.

**`zenwave/flowStateGraph`** (`ZflExplorationJson.kt:44-45, 112-133`) answers for one start:
- `nodes`: `{ id, members: { Order: "CREATED", … }, pending: [{ event, command }], continuations?, timers, ends, atRest, expanded, verdict? }`
- `edges`: `{ from, to, kind, command | timer, trigger?, line?, emits, assumed?, outcomes? }`

There are two gaps:
- An **edge** carries neither the member diff nor the EventFlow node and edge ids. Only a **trace step** has `diff`, `flowNodes` and `flowEdges` (`:97-110`). A view of the whole graph would have to recompute the diff from the two nodes, and could not highlight the EventFlow diagram for an arbitrary edge.
- Ids are stable across runs of an unchanged flow, and the graph is cut at `stateCap`.

**The other explorer requests:**
- `zenwave/flowExploration`: findings, each with a trace.
- `zenwave/flowTrace`: a Mermaid sequence diagram of a finding, or the shortest trace to a `stateId`.
- `zenwave/flowWalk`: per-variant findings and end-line hints.

All are on both servers ([table](../flows/lsp-visualization-requests.md)).

**VS Code** (`src/flowexplorer/`, `src/flowwalk/`):
- From a finding's code action, "show counterexample" draws the sequence diagram ([FX-R12](../dsl-kotlin/flow-explorer.md#fx-r12)).
- "Replay" opens the EventFlow diagram and highlights the current step, with next and previous ([FX-R13](../dsl-kotlin/flow-explorer.md#fx-r13), `feature.ts:131-219`).
- Variant marks and end-line inlay hints come from the walk ([FV-R8](../dsl-kotlin/state-machines.md#fv-r8), [FV-R9](../dsl-kotlin/state-machines.md#fv-r9)).
- Language model tools for agents ([FX-R14](../dsl-kotlin/flow-explorer.md#fx-r14)).
- Nothing draws the state graph or shows member states over time.

**Confidence today:**
- dsl-kotlin `ZflFlowExplorerTest.kt` holds unit tests on fixtures.
- [FX-AC1](../dsl-kotlin/flow-explorer.md#fx-ac1) compares findings, not counts, with the prototype ([FX-T2](../dsl-kotlin/flow-explorer.md#fx-t2), `04_explore.py`, kept outside the workspace in the ivangsa.com repository).
- The [FV/7 Arcadia walk report](fv7-arcadia-walk.md) read the results by hand.
- There is no catalogue of small flows with a known answer, no differential run against an independent explorer, and no mutation tests.

## What the conversation has to settle

### 1. What a picture of "the state of every member, and how each command changes it" is

The core question. Candidates, which can be combined:

| | Picture | Good at | Weak at |
| --- | --- | --- | --- |
| A | **Timeline (swimlanes)**: one row per view member, one column per step of a trace; a cell holds the member's state and is marked when the step changes it; pending deliveries and timers in rows of their own | how each command changes each member; reads like a test | one trace at a time, not the branching |
| B | **State graph**: nodes are explored states labelled by the member tuple, edges are steps; bad states at rest red, good green | the branching and the interleavings the explorer found | hundreds of nodes for Arcadia; labels get long |
| C | **Quotient graph**: only states at rest as nodes, each edge a run of steps between two of them, expandable | the size problem of B | hides the races inside a run, which are what the explorer finds |
| D | **Per-member lifecycle diagrams**: each member's `@lifecycle` as a small state machine, the current state lit, all advancing together on play | ties back to the ZDL the user wrote; shows unused states (E6) | the joint state is spread over several diagrams |
| E | **The EventFlow diagram** with the step lit (exists, FX-R13) | where in the flow the step is | says nothing about member states |

The agent's proposal is a panel with three areas kept in sync: B or C to choose where to go, A (or D) for the member states, and E for where the step is in the flow.

### 2. Navigation and "play"

- Clicking a node gives that state's members, pending deliveries, timers and ends, plus the shortest trace to it (`flowTrace` with `stateId` exists).
- Play, step forward and step back along a trace.
- **Manual simulation:** at a node, list the enabled steps and let the user pick one, like Spin's or TLC's simulators. This is the most direct way for the owner to check the explorer against their own understanding of the flow.
- From a finding, open the panel at the bad state, with its trace loaded.
- Filters: one member, one command, only states at rest, only bad paths.
- Cross-links: a step opens its source line, and a member state opens its ZDL `@lifecycle` or `@transition` row.

### 3. Data the view needs that the server does not give yet

- The member diff, and the EventFlow node and edge ids, **on every edge**, not only on trace steps.
- The enabled steps of a node, for manual simulation. Outgoing edges are enough if the graph is complete. A cut graph (`expanded: false`) needs a request that expands one node.
- Member metadata: the lifecycle enum of each member in declared order, and the `@transition` rows. Today that comes from the ZDL, not from the explorer.
- Scale: request the graph per start, page or cut it, and decide whether the server or the client builds the quotient (C).

### 4. The messages

Today's message, for example "orderCancelled reached with Payment CAPTURED; expected [VOIDED, ...]", states the check but not the story. A shape to discuss:
- **What happens**, in plain words.
- **How it gets there**: the commands of the trace, one line.
- **What is expected**: the `end` line, the `from` of the row.
- Links: replay, sequence, open in the panel.

Whether the message text comes from dsl-kotlin (shared by every client) or is built by VS Code from the JSON.

### 5. Confidence in the explorer itself

A view helps a human check the explorer, but it proves nothing. Options:

1. **A catalogue of small flows with known answers**, one or more per check E1 to E8 and per switch. Each states its expected findings *and* its expected state count, worked out by hand and written beside the flow. It would be the explorer's acceptance suite.
2. **Mutation tests**: change a flow that passes (remove an `unless`, widen a `from`, drop an `on`) and check that the expected finding appears.
3. **A second, independent explorer as an oracle**: run the prototype `04_explore.py`, which lacks `and` joins and `on … call`, or emit TLA+ and run TLC, over the catalogue, and compare. This is the strongest option and the most expensive. TLA+ emission is v2 in the explorer's Scope.
4. **Manual simulation in the panel** (section 2), as the owner's own check.

The question is which to do, in what order, and what "confident enough" means, for example "the catalogue passes and the oracle agrees on all of it".

### 6. Ownership and order

| Repository | Would own |
| --- | --- |
| dsl-kotlin | richer edges, node expansion, member metadata, message text, the catalogue and mutation tests |
| zenwave-lsp | the requests and their wire shape |
| vistas or a new webview | drawing B/C, A and D; the EventFlow highlighting exists in vistas |
| VS Code | the panel, play and simulation, links from findings |

The agent's proposed order:
1. Messages and links.
2. The catalogue and mutation tests.
3. Richer edges and node expansion.
4. The panel with A, B/C and E.
5. The oracle, if the catalogue leaves doubts.

## Constraints

- No change to the ZDL, ZFL or ZW languages without the owner's explicit approval. The view reads what the explorer already explores.
- Everything stays experimental, like the rest of the [flow explorer](../dsl-kotlin/flow-explorer.md).
- It has to work in VS Code desktop and in VS Code for the web (the `lsp-js` server in a worker), with no Java.
- VS Code work lands on `feature/*` branches. A push to `develop` publishes a pre-release.

## Open questions for the owner

1. Which picture or pictures from section 1, and which one comes first?
2. Is manual simulation (picking the next step) wanted, or is replaying traces enough?
3. Should the view read the whole graph from the server, or ask for one node at a time?
4. Which of the confidence options in section 5, and what counts as done?
5. Should messages be written once in dsl-kotlin, or per client?
6. Does a new webview own the drawing, or vistas?
7. Which flows are the reference examples: Arcadia `place-order-flow.experimental.zfl`, the Pista Aberta flows (no `view`, [FX-T6](../dsl-kotlin/flow-explorer.md#fx-t6)), or new small ones?
