# EventFlow

<a id="eventflow"></a>

How a ZFL flow becomes an interactive diagram in an IDE, and how the user gets
from a node in that diagram back to the code that defines it.

One document covers the whole chain on purpose: the visual app, the language
server and the IDE host each own a piece, and the interesting rules are the ones
that cross the seams.

**Status:** draft, 2026-10-29, checked again 2026-10-31: the view selector is built on the `feature/preview-eventflow-storming` branches, not yet reviewed, and the page has no outbound node messages. EF-R11 to EF-R14 were agreed with the owner on 2026-11-01 and are not built. Rules marked *exists* describe verified current
behaviour. Rules marked *proposed* are what we want and have not agreed or built.

## 1. Scope

In scope: viewing a ZFL flow and a service map; the controls on the page; the
actions a user can take on a node (select, open its code, show it elsewhere); the
messages between page and host; the data the language server supplies.

Out of scope: how a flow is *laid out* (the server does it, see
[decision 0001](../decisions/0001-layout-stays-on-the-server.md), and [EF-R14](#ef-r14) for saved positions); how Mermaid
previews work (see [model preview](../zenwave-platform-vscode/model-preview.md)); editing a model
from the diagram (a round trip into ZFL is its own contract and not wanted yet);
the Event Storming whiteboard.

## 2. Who owns what

| Piece | Repository | Owns |
| --- | --- | --- |
| View models and layout | `dsl-kotlin` | `FlowViewModel`, `ServiceViewModel`, positions, node ids, source references |
| Requests and destinations | `zenwave-lsp` | `zenwave/eventFlowViews`, hierarchy, `zenwave/symbolAt`, resolving *where a node's code is* |
| Renderer | `zenwave-architectural-vistas`, `packages/eventflow` | React Flow drawing, node components, the context menu, zoom and fit |
| Page | `zenwave-architectural-vistas`, `packages/eventflow-page`, `apps/eventflow-webview`, `apps/eventflow-toolbar-webview` and `packages/eventflow-webview` | The component both pages embed, the built pages and their controls, the message protocol, its version |
| VS Code host | `zenwave-platform-vscode`, `src/eventflow/` | Hosting the page, forwarding view models, performing the actions the page asks for |
| IntelliJ host | `ZenWaveDomainModelEditor` | Same role, over JCEF |

The page never learns what a flow *means* and never decides where code lives. The
host never learns how a flow is drawn. The server is the only party that knows the
model, so it is the only one that can say what a node points at.

## 3. How it works today (verified 2026-10-29)

<a id="ef-t1"></a>
**Data path.** (Request details in [lsp-visualization-requests](lsp-visualization-requests.md).) The server answers `zenwave/eventFlowViews` for an open ZFL
document with `{ flowGraph, serviceGraph }`, already laid out. The host forwards
both unchanged in a `renderBundle` message.

<a id="ef-t2"></a>
**Messages.** (Full wording in [eventflow-webview-protocol](eventflow-webview-protocol.md).) Page to host: `webviewReady` with the protocol name and version, and `viewModeChanged` from the page with a selector.
Host to page: `renderBundle`, `setViewMode`, `setDisplaySettings`, `highlightNode`,
and a legacy `renderGraph`. Unknown messages are ignored. Messages sent before the
renderer starts are queued. Full table in the package README of
`@zenwave360/vistas-eventflow-webview`.

<a id="ef-t3"></a>
**Source references.** Each flow node carries `sourceRef` with `file`, `line` and
`column`. That is a *point*, not a range. Whether `file` is a path or a URI the IDE
can open directly has not been checked.

<a id="ef-t4"></a>
**Matching with the tree.** Hierarchy nodes carry `viewNodeIds`, the ids of the
diagram nodes standing for the same concept. Ids look like `command:<name>`,
`event:<name>`, `policy:<triggers>:<command>`, `group:<System>><Service>`. This is
how a selection in the Model tree becomes a `highlightNode`.

<a id="ef-t5"></a>
**Hierarchy nodes point at the declaring document.** A system, service or command
whose flow annotates a ZDL carries that ZDL's `sourceUri` and `sourceRange`. So
the ZDL destination already exists for the tree; it does not yet exist for the
diagram's nodes.

<a id="ef-t6"></a>
**What the page cannot do.** The React component takes an `onNodeClick(nodeId,
sourceRef)` callback, but the built page registers nothing and sends nothing to
the host on a click. The `editable` flag defaults to true, so nodes can be dragged
today; what happens to a moved position is undefined (see EF-Q7).

<a id="ef-t7"></a>
**What the DSL has for positions (read 2026-11-01).** `FlowNode.position`, `hasLayout()`, `withoutLayout()`, and `toJson`/`fromJson` of a whole view model, in `dsl-kotlin`. There is no way to apply positions: `GenerateFlowViewFromZfl` always runs ELK. So exporting a full model
works, and importing positions in place of ELK does not exist yet. Whether edges carry routes from ELK that would go stale was not checked.

## 4. Rules

### Reading the diagram

<a id="ef-r1"></a>
**EF-R1 (exists). The host sends a model; the page draws it.** The page renders
what it is given, accepts messages before it is ready, switches view without the
model being resent, and shows a waiting state, never an empty diagram, when a view
has no model.

<a id="ef-r2"></a>
**EF-R2 (exists). The page is self-contained and versioned.** It loads under a
strict content security policy with no remote resources, states its protocol
version in a place a host can read without running it and in `webviewReady`, and
ignores messages it does not know. The version changes only for changes a host
cannot ignore. See [decision 0003](../decisions/0003-protocol-version-is-separate-from-package-version.md).

<a id="ef-r3"></a>
**EF-R3 (partial: the IntelliJ tool window, arrow keys and a pointer click on the selector are not checked).
The application that embeds the diagram owns the controls.**
The diagram is one component, with no control for choosing a view. Each application
embeds that component and adds the controls its host lacks, so IntelliJ does not
show a control twice:

- The minimal page has no selector. It is for a host with its own controls, as
  IntelliJ has a Swing toolbar.
- The page with a selector adds Flow and Systems. It is for a host without such a
  toolbar inside the editor, as VS Code. VS Code keeps its title bar icon as well,
  because that is the route its commands and keybindings use.

Zoom and fit are the controls the visualizers already draw inside the diagram, so
both pages have them. Focus is not part of this rule (EF-Q1).

A host may still send `setViewMode` for its own commands, and both routes end in the
same state: when the user changes the view in the selector, the page sends
`viewModeChanged` and the host records it. The page does not send `viewModeChanged`
for a change the host asked for, and the minimal page never sends it.

<a id="ef-r11"></a>
**EF-R11 (proposed). The toolbar's controls sit on the right.** This applies to the page with a selector, and includes the variant selector of [EF-R12](#ef-r12).

<a id="ef-r12"></a>
**EF-R12 (proposed). A dropdown shows one variant of the flow.** It lists the full diagram and each variant, as the Sequence Diagrams selector does. Choosing a variant hides the others and shows that one with automatic layout, which the server computes
([decision 0001](../decisions/0001-layout-stays-on-the-server.md), [LVR-R18](lsp-visualization-requests.md#lvr-r18)). It never reads or changes saved positions, and a node moved in a variant is not saved. For example, after choosing the `OrderCancelled` variant and going back to the full
diagram, the user's positions are as they were. It applies to the Flow view, not to Systems. As in [EF-R3](#ef-r3), the minimal page has no selector, and its host sends the choice. This is built first, and the visual ZFL editor is designed on top of what results.

<a id="ef-r13"></a>
**EF-R13 (proposed). A diagram opens as far out as it can with the first start in view.** It opens at the zoom that fits the whole diagram, down to the renderer's minimum zoom, anchored to the left rather than centred, and with the first `start` node on screen and vertically centred. When the whole
diagram fits, all of it is shown, even if that moves the `start` off the vertical centre. When it does not fit, the first `start` is on screen at the left edge, even if that leaves nodes to its left out of view. For example, a
flow too wide to fit at the minimum zoom opens at that zoom with its first `start` near the left edge. Systems has no `start`, and keeps fitting the whole diagram.

<a id="ef-r14"></a>
**EF-R14 (proposed; defined, and left to implement after [EF-R12](#ef-r12)). The user can save the positions of a full diagram.** A *Save positions* control appears once the user has moved something in the full diagram. It writes a file beside the model: `checkout.zfl` saves to `checkout.zfl.positions.json`,
in the workspace, so it can be committed. Reopening the diagram uses that file if it exists and applies; otherwise the diagram has automatic layout and says why, and the file is left alone. Only saving ever writes it. See
[decision 0022](../decisions/0022-saved-positions-are-a-file-beside-the-model.md).

The file holds, by node id: `{ "schema": "zfl.eventflow.positions@1", "flow": { "command:ReserveCopy": { "x": 120, "y": 40 } } }`, with sorted keys and whole numbers, so diffs stay small. A file applies when it parses, its schema is known and every node of the
current diagram has a position; ids it has beyond those are ignored. The rename problem of [EF-Q8](#ef-q8) therefore falls back to automatic layout, not to a wrong picture. The host reads and writes it, so this works on every host with a writable workspace, and the server applies it, so both IDEs draw the same picture.
<a id="ef-r26"></a>**EF-R26 (proposed). Lanes keep their own positions and lane order, in the same file.** Each lanes choice ([EF-R24](#ef-r24)) has its own section in the positions file of [EF-R14](#ef-r14), schema `zfl.eventflow.positions@2`: `{ "schema": "zfl.eventflow.positions@2", "flow": { … }, "lanes": { "systems": { "order": ["Orders", "Inventory"], "nodes": { "command:ReserveCopy": { "x": 120, "y": 16 } } }, "services": { … } } }`. `flow` is the no-lanes layout, unchanged. In a lanes section, `order` is the lanes top to bottom and `nodes` gives each node `x` and its `y` relative to the top of its lane, so moving a lane keeps its nodes' places. Saving writes only the section of the current choice and keeps the others. The lane order applies on its own: a lane the file does not name goes last, a name with no lane is ignored. The node positions apply as in EF-R14: when a node has no position or is now in another lane, the layout is automatic and the diagram says why. Only the full diagram is saved; variants and groups of variants ([EF-R25](#ef-r25)) are always laid out automatically. A `@1` file is read as its `flow` section, and the first save with lanes writes `@2`. One file per model was the owner's choice on 2026-11-22, over one file per lanes choice.

<a id="ef-r15"></a>
**EF-R15 (proposed). A call is a solid line.** The edge from a policy to the command it calls (`CALL`) is drawn solid, in its own colour; dashes stay for the edges that are not a direct call (outcome handlers, triggers, conditions, errors). The owner asked for it on 2026-11-04, after testing the pre-release build.

<a id="ef-r16"></a>
**EF-R16 (proposed). A response is a read model, not an event.** What a command answers with `response`, or the response half of `emits response`, is drawn as a square green node, the Event Storming read model, with a new node type `READ_MODEL`. It is never drawn as an orange event. An `emits response Y` draws both: the event `Y` and the read model `Y`. The server builds the node ([decision 0001](../decisions/0001-layout-stays-on-the-server.md)), and a page that does not know `READ_MODEL` draws it as a plain node rather than failing ([EF-R2](#ef-r2)).

<a id="ef-r17"></a>
**EF-R17 (proposed). A start shows who or what starts the flow.** The `START` node carries `startKind`: `timer` when the `start` has `@time`, else `actor` when it has `@actor`, else `system`. The page draws the start as a yellow circle with a large icon for each kind (a person, a clock, a gear or server), with no square behind it, and the actor's name below it when there is one, so `@actor(Scheduler) @time("…") start BookingReminderDue` reads as a timer started by `Scheduler`. A missing `startKind` is drawn as today.

<a id="ef-r18"></a>
**EF-R18 (proposed). With `emits response Y`, the event hangs from the read model.** The command points to the read model `Y` ([EF-R16](#ef-r16)), and the event `Y` follows the read model, not the command: `command → readModel:Y → event:Y`. The edge between them is a plain causation edge (solid grey, no label), and the policies on `Y` still start from the event. A plain `emits Y` and a plain `response Y` are unchanged. The owner asked for it on 2026-11-04, to stop drawing the same fact as two parallel branches.

<a id="ef-r19"></a>
**EF-R19 (proposed). A call's responses do not connect to the outcomes of the command that made the call.** When `call X` is followed by `on R response S` (or `emits`), no edge is drawn from `X`'s response `R` to the caller's outcome `S`. The call edge and the outcome label already say it, and those edges crossed the diagram. Which response of which call leads to an outcome stays in the sequence diagrams and in the variants ([EF-R12](#ef-r12)). An `on X emits Y` inside a `do` is different: it is an exit of the command ([ZFL-R1](../dsl-kotlin/zfl-language.md#zfl-r1)), so the graph draws a command → event `Y` edge, with the response `X` as its outcome, even when the command has no `emits Y` line of its own. The owner asked for it on 2026-11-04.

<a id="ef-r20"></a>
**EF-R20 (exists). A variant's title follows the path.** It reads `from X → a → b to Z`: the start, the choices taken in order, and the end outcome. With no choices it is `from X to Z`. The EventFlow dropdown ([EF-R12](#ef-r12)) and the Sequence Diagrams selector use the same title, built once in `dsl-kotlin`. The owner asked for it on 2026-11-05 (PX/10.3).
<a id="ef-r25"></a>**EF-R25 (proposed). The variant dropdown is a tree, grouped by outcome.** The dropdown of [EF-R12](#ef-r12) groups the variants by their end outcome, one group per outcome, in the order the flow's `end` declares them. Inside a group the variants form a prefix tree of their steps: a run of steps with no branch is one line, and each line shows only the steps it adds to its parent, indented with `├─`, `│` and `└─`. Long runs inside a line are shortened with `…`; the full title of [EF-R20](#ef-r20) is the option's tooltip and is shown in the toolbar once chosen. Choosing a leaf shows that one variant. Choosing a line that has children shows every variant under it together, with automatic layout, as one variant is shown today. *Full diagram* stays first. A text filter over the list is later work. The owner asked for it on 2026-11-22, after a flow whose list no longer fit on screen.

<a id="ef-r26"></a>**EF-R26 (proposed). A cycle is drawn once, as a loop.** When a variant runs through a cycle of the flow (a retry such as `retryPayment` until `PaymentRetryExhausted`), its sequence diagram draws the cycle's steps once inside a Mermaid `loop` block labelled with the command that repeats, and then the exit of the cycle; it does not repeat the same messages once per turn. Variants that differ only in how many turns they take are one variant, and its title of [EF-R20](#ef-r20) names the cycle once. *Example:* the payment retry is drawn as `loop retryPayment` with its call and answer inside, followed by `PaymentRetryExhausted`, instead of `retry, retry, retry, exhausted`. The owner reported the repetition on 2026-12-22; it has been there since the sequence diagrams exist. The explorer's counterexample traces ([FX-R12](../dsl-kotlin/flow-explorer.md#fx-r12)) are not variants and keep every turn they took.

<a id="ef-r21"></a>
**EF-R21 (exists). A policy shows its title, its actor or its timer.** A policy node carries `title`, and `policyKind` (`actor` or `timer`) with the actor's name or the timer's text, from [ZFL-R5](../dsl-kotlin/zfl-language.md). The page writes the title in place of the policy's text and draws a person icon for `actor`, with the name, or an hourglass for `timer`. A node with none of them is drawn as today. The owner asked for it on 2026-11-05 (PX/10.5).

<a id="ef-r22"></a>
**EF-R22 (exists). The page's own controls and messages live in the page.** The toolbar has a *Humanize labels* toggle. The page tells the host when it changes, and the host keeps the choice for that diagram. VS Code's title bar no longer shows *Humanize Labels* or the view switch, but the palette commands stay. A status bar at the bottom of the page shows the page's messages: saved positions applied, not applied with the missing nodes, and a failed save, which the host sends as `savePositionsFailed`. The toolbar shows no messages. The owner asked for it on 2026-11-05 (PX/10.1, PX/10.2, PX/10.7).

<a id="ef-r23"></a>
**EF-R23 (exists). Only a change lays the diagram out again.** Edits are coalesced as today. Focusing the diagram or its text, opening the text, or saving without a change does not ask the server for a new layout. A refresh is skipped when the text version, the variant, the view, the labels choice, the lanes choice ([EF-R24](#ef-r24)) and the positions file (not read with lanes) are all unchanged since the last one. The owner asked for it on 2026-11-05 (PX/10.8). Server lifecycle and manifest changes invalidate the remembered inputs, so a restart still refreshes. Implemented in `zenwave-platform-vscode/src/eventflow/session.ts`; focus-only LSP status updates no longer emit a server change (`src/lsp/feature.ts`). Checked with the extension unit tests on 2026-11-05; desktop/browser smoke was not run.

<a id="ef-r24"></a>
**EF-R24 (exists). The flow can be drawn in lanes.** A *Lanes* control in the page's toolbar offers *No lanes*, *Systems* and *Services*. With lanes, the flow is drawn in full-width horizontal bands, one per system or per service, laid out on the server ([decision 0001](../decisions/0001-layout-stays-on-the-server.md)) after the usual layout. The bands follow the order in which each system or service first appears in the flow's text, and commands with no service ([ZFL-R8](../dsl-kotlin/zfl-language.md#zfl-r8)) share one last band. A command and the events it emits are in its band; a policy is in the band of the command it calls, and a start in the band of the command its policy calls; when they call none or several, the first command in text order decides. This is presentation only; an event or read model shared by commands in several bands is drawn with the earliest of them. Variants ([EF-R12](#ef-r12)) are drawn in the chosen lanes too, with automatic layout. The page tells the host the choice as an additive message, and the host keeps it per diagram as it keeps the labels choice ([EF-R22](#ef-r22)); a lanes change refreshes the diagram ([EF-R23](#ef-r23)). In VS Code the setting `zenwave.eventflow.lanes` (`none` by default) is the first choice of a new diagram, and the palette command *ZenWave: EventFlow Lanes…* changes it. The control shows only when the server offers lanes (`experimental.flowLanes`), and only on the flow view. The lane's name is written at the bottom, inside the lane, in a large label (36 px). With lanes on, a node can be dragged inside its own lane, and a lane can be moved up or down from a handle on its title; on release the lanes are stacked again in their new order. This is on screen only: nothing is saved, and a new layout (a new bundle from the server) puts everything back where the server placed it. Lanes save their own positions and lane order ([EF-R26](#ef-r26), proposed 2026-11-22); until that is built, with *Systems* or *Services* the layout is always automatic and *Save Positions* is off, and *No lanes* keeps the positions file as it is. The service map stays as it is, behind the palette commands and `defaultView`, and protocol v1 keeps its meaning. The owner decided it on 2026-11-05 (PX/10.4, [lanes analysis](../roadmap/eventflow-lanes.md)).

### Acting on a node

<a id="ef-r4"></a>
**EF-R4 (proposed). The page does not know where code is.** It receives, per node,
the list of actions that are available, and offers exactly those. A node with no
destination for "open ZDL" does not show "open ZDL". An action that cannot work is
absent, not greyed out and not failing. See
[decision 0004](../decisions/0004-node-actions-are-declared-by-the-host.md).

<a id="ef-r5"></a>
**EF-R5 (proposed). The page reports intent, the host acts.** Clicking, double
clicking or choosing a menu entry sends the host the node id and the action id.
Opening a file, moving the cursor and revealing in a tree are the host's work,
done the way that IDE does them. Which gesture means what is the gesture table of
[NAV-R1](../zenwave-lsp/navigation-spec.md#nav-r1), and what a node's menu offers is
[NAV-R3](../zenwave-lsp/navigation-spec.md#nav-r3).

<a id="ef-r6"></a>
**EF-R6 (proposed). Well-known actions.** These ids mean the same in every host.

| Action | Meaning | Available when |
| --- | --- | --- |
| `open-zfl` | Open the ZFL text at the node's definition | the node has a source reference |
| `open-zdl` | Open the ZDL declaration the node refers to | the server resolves a ZDL location for it |
| `open-asyncapi` | Open the AsyncAPI definition of an event or command | the server resolves one (see EF-Q3) |
| `reveal-in-model` | Select the matching node in the host's Model tree | the node has a hierarchy counterpart |
| `focus` | Centre the diagram on the node and highlight it | always |

A host may add its own actions with ids it namespaces. A page that meets an action
id it does not know still shows the entry under the label it was given.

<a id="ef-r7"></a>
**EF-R7 (proposed). The default action.** Double click on a node runs the first
available of `open-zfl`, nothing otherwise. Single click selects and tells the host
about the selection, so the host can sync its tree. Ctrl+click goes to the node's
definition, as on every surface ([NAV-R1](../zenwave-lsp/navigation-spec.md#nav-r1)):
for a command, its ZDL method ([NAV-R11](../zenwave-lsp/navigation-spec.md#nav-r11)).

<a id="ef-r8"></a>
**EF-R8 (proposed). Labels come from the host.** The page needs no strings for
actions it has never heard of, and the host knows its own vocabulary ("Go to
Definition", "Reveal in Explorer").

<a id="ef-r9"></a>
**EF-R9 (proposed). A failed action says so.** If the host cannot open what was
asked (the file is gone, the server is down), the user is told by the host. The
page does not retry and does not assume success.

<a id="ef-r10"></a>
**EF-R10 (exists). Additions keep the protocol version.** New message types and
new optional fields do not change `protocolVersion`. A host that has not been
updated simply never sends the new messages, and the page behaves as today.

## 5. Proposed messages (draft)

Names are provisional. They follow the existing conventions: a `type` string and a
`payload` object.

Page to host:

```json
{ "type": "nodeSelected", "payload": { "nodeId": "command:ReserveCopy" } }
{ "type": "nodeAction",   "payload": { "nodeId": "command:ReserveCopy", "actionId": "open-zdl" } }
```

Host to page:

```json
{ "type": "setNodeActions", "payload": { "actions": {
    "command:ReserveCopy": [
      { "id": "open-zfl", "label": "Go to ZFL" },
      { "id": "open-zdl", "label": "Go to ZDL" }
    ]
} } }
```

`setNodeActions` can be sent whenever the answer changes, for example after the
server resolves destinations that were still loading. Nodes missing from the map
have no actions.

The example only shows the shape. Whether one map for the whole model is the right
size, or actions are fetched when a menu opens, is EF-Q5.

## 6. Where the data comes from

For a node to offer an action, someone has to have resolved its target:

| Action | Source today | Gap |
| --- | --- | --- |
| `open-zfl` | `sourceRef` on the node | confirm it is openable and whether a point is enough (EF-Q4) |
| `open-zdl` | hierarchy node `sourceUri` / `sourceRange` | join hierarchy and diagram through `viewNodeIds`; diagram nodes have no ZDL location of their own |
| `open-asyncapi` | none found | needs an owner (EF-Q3) |
| `reveal-in-model` | `viewNodeIds` | none |
| `focus` | page only | none |

The host does the join. For each diagram node it looks at the hierarchy counterpart
and builds the action list from what the server gave it. If the server learns to
return destinations directly, the host's join gets smaller; the page does not
change.

## 7. Per host

**VS Code.** The EventFlow custom editor already exists, is bound to its
document, and relays `eventFlowViews` verbatim. It would additionally: build
`setNodeActions` from the server's answers, handle `nodeAction` by opening
locations through the existing navigation code, and tell the user when something
cannot be opened. Capabilities decide which actions exist: no language server, no
destinations. The browser host has no `zenwave-sdk`, but this feature does not
need it.

**IntelliJ.** Same contract over JCEF. It talks to the model in process rather
than over LSP, so the join in section 6 happens against its own APIs. The page
must not need to know which.

## 8. Open questions

<a id="ef-q1"></a>
**EF-Q1. What does Focus do?** Fit the whole diagram, centre the selection, or
focus the node the host's tree has selected? These are different contracts. The
`focus` action in EF-R6 assumes the second.

<a id="ef-q2"></a>
**EF-Q2. What survives closing and reopening?** Selected view and viewport: per
document, per tab, or reset?

<a id="ef-q3"></a>
**EF-Q3. Where does the AsyncAPI destination come from?** Nothing in the view
model or the hierarchy refers to an AsyncAPI file. Options: the manifest knows
which AsyncAPI an event belongs to and the server resolves it; or a ZDL/ZFL
annotation names it. Needs an owner in `zenwave-architecture` or `dsl-kotlin`.

<a id="ef-q4"></a>
**EF-Q4. Is a point enough?** `sourceRef` gives line and column. Opening a file at
a position works; selecting the whole declaration would need a range.

<a id="ef-q5"></a>
**EF-Q5. One map or on demand?** Sending actions for every node up front is simple
and may be large for a big model. The alternative is the page asking the host when
a menu opens, which needs a request-and-reply on the message channel.

<a id="ef-q6"></a>
**EF-Q6. Native or page-rendered context menu?** A page-rendered menu works the
same in both IDEs. VS Code's native menu (`data-vscode-context`, `webview/context`)
looks right there and nowhere else. The draft assumes page-rendered. **Answered 2026-11-22: native VS Code menu** (`webview/context` with `data-vscode-context`), since IntelliJ is in maintenance. The page keeps reporting intents ([EF-R5](#ef-r5)); the standalone harness may show a plain page menu for testing.

<a id="ef-q7"></a>
**EF-Q7. Moving and resizing.** Answered 2026-11-01 by the owner: saved by the user's explicit action, in a file beside the model, for the full diagram only ([EF-R14](#ef-r14)). Resizing stays open.

<a id="ef-q8"></a>
**EF-Q8. Are node ids stable across edits?** Ids like `command:<name>` change when
a name changes. For selection and `highlightNode` that is fine; for any stored
state (EF-Q2, EF-Q7) it is not.

<a id="ef-q9"></a>
**EF-Q9. What should a partly matching positions file do?** [EF-R14](#ef-r14) applies a file only when every node has a position, so one new command loses the whole arrangement until the user saves again. The alternative is to keep what matches and place the new nodes, as
the visual ZFL editor's ZVE-R10 wants, on branch `feature/zfl-visual-editing`. Decide when EF-R14 is built, using what the variants work leaves. How to get back to automatic layout once a file applies also belongs here.

**Answered 2026-11-04 (PX/6.3), the cheap way:** a file applies all or nothing, as EF-R14 says; one new node means automatic layout and a note naming the nodes without a position, until the user saves again. Getting back to automatic layout is deleting the file: the host offers *Discard Saved Positions* in the diagram's title bar menu when the file exists, after a confirmation. Keeping what matches and placing only the new nodes is left to the visual ZFL editor (ZVE-R10).

## 9. Sources

Facts in section 3 come from reading, on 2026-10-29:

- `zenwave-architectural-vistas/packages/eventflow-webview/README.md`
- `zenwave-architectural-vistas/packages/eventflow/src/EventFlowVisualizer.tsx`
  and `types/FlowViewModel.ts`
- [visualization requests](lsp-visualization-requests.md#wire-reference) (requests, hierarchy and `viewNodeIds`) and the [webview protocol](eventflow-webview-protocol.md)
- [VS Code client architecture](../zenwave-platform-vscode/architecture.md)
