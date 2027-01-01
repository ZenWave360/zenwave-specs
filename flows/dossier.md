# Dossier

<a id="dossier"></a>

A document made from the specs of a system, for a person to read instead of navigating the models. It starts from the use cases and links down to the design that implements them.

**Status:** partial, and about to change. On 2027-01-01 the owner decided after trying it on a real project that it is [one short document for everybody](#one-document), DOS-R34 to DOS-R42, not built. The older rules say what the code does until then, and each one that changes says so. The code is local, except the one of dsl-kotlin, which is in 1.14.0 as experimental. Designed with the owner 2026-12-24 and redesigned 2026-12-29; what an agent added says *agent's detail*. The questions of the first session are in the [brief](../work/dossier-brief.md).

## What it is for

It supports a spec-driven workflow, where the models are the spec. Two readers approve the same spec from different sides:

| | Stakeholders | Architects |
| --- | --- | --- |
| Question | Did you understand my business? | Is the design correct and complete? |
| Interested in | use cases, glossary, perhaps flowcharts or sequence diagrams | also APIs, aggregates, commands, events, ADRs |

Both read the same document ([DOS-R34](#dos-r34)). Architects use it to approve an iteration. To know a system, look something up or review the whole design they navigate: the welcome page, the [Spec Tour](spec-walkthrough.md), the [navigation map](navigation-map.md), Model Docs and ZDL Diagrams.

**What is approved is the spec, not the document.** Approving means tagging the commit the dossier came from. The document is disposable: nobody edits or maintains it. Feedback changes the spec, and a new dossier is generated.

**Out:** editing models from the dossier, signatures or a record of who approved, examples with results, templates and styles, a PDF or Word converter, any new function in zenwave-sdk.

<a id="who-owns-what"></a>
## Who owns what

| Repository | Owns |
| --- | --- |
| dsl-kotlin (`dsl-docs`) | reading a use case, what it reaches, the Markdown document and its annex, the comparison of two versions of the models. It reads no files and no git |
| zenwave-lsp | reading the files and serving the requests, as in [decision 0020](../decisions/0020-previews-come-from-dsl-docs-through-the-server.md) |
| zenwave-architectural-vistas | the page with the index and the preview, reusable in IntelliJ and on the web |
| zenwave-platform-vscode | opening the page from an iteration or a project, reading git, saving the exports, opening a diagram from a link |
| zenwave-sdd | writing the use cases, in `zenwave-grill-domain` |

zenwave-sdk has no part. Its `DslDocsPlugin` only wraps `dsl-docs` and may be discontinued (owner, 2026-12-24).

## What exists today

<a id="dos-t1"></a>
**DOS-T1.** `DslDocs` of dsl-kotlin has one call, `dossier(input)`, that gives the Markdown and its problems. The input has the text of the files, the iteration it is made from or nothing for the whole project, the version of each repository, the older files to compare with, the title, the date and the boxes of the annex. Experimental. The one of Arcadia is the snapshot `snapshots/dossier/arcadia-project.md` of its tests. Branch `feature/dossier-one-document`, local. Read 2027-01-01. Until the next release, 1.14.0 has the older one, with outline, presets and selection.

<a id="dos-t2"></a>
**DOS-T2.** The levels below the use case are already in the models. A ZFL names the ZDL of each system with `@zdl(…)`, its services and their commands, and the actor of a start with `@actor(…)`. The use case is the only new level. Read 2026-12-24 in the `place-order-flow.zfl` example of zenwave-sdd.

## Use cases

<a id="dos-r1"></a>
**DOS-R1 (proposed). A use case is something an actor wants to achieve with the system, and every way it can end.** The actor is a person, a role or another system, and could leave satisfied when it ends. An intermediate step, an internal reaction, a screen, an endpoint or a table is not a use case. A new field is a change to an existing use case. *Example:* "Book a slot" is one; "check availability" inside the booking is not, nor is `when PaymentAuthorized do confirmOrder`.

<a id="dos-r2"></a>
**DOS-R2 (exists). A use case is one Markdown file of the spec, with a fixed form.** It has a title, the actor, the goal and the list of outcomes in business words, and links to the models. It does not repeat the steps or the alternative paths, which come from the flow or the event model. It belongs to the spec and is approved with it, so it is never written in the dossier's own file. *Example* (the exact form is an agent's detail):

```markdown
# Book a slot

- **Actor:** Citizen, or Staff on their behalf
- **Goal:** have a place in a sports facility at a given time
- **Outcomes:**
  - the slot is booked
  - someone else took the slot first
  - the booking is rejected
- **Model:** [BookSlotFlow](../business-flows/book-slot.zfl#BookSlotFlow)
```

<a id="dos-r3"></a>
**DOS-R3 (exists). A use case links to a flow, to an event model ([DOS-R26](#dos-r26)), or straight to an element of a ZDL.** The link is a normal Markdown link, with the short name of the element after `#`, never a line number: `#PlaceOrderFlow`, `#OrdersCheckoutService.confirmOrder`, `#Order`, `#Order.status`, `#OrderCreated`. The path of the file is relative, also when the model is in another repository cloned beside this one, as the first path of `@zdl` is; such a link does not open on GitHub, and one in the same repository opens the file without going to the element. A name that finds nothing, or more than one element, is a warning. *Example:* `[publishProduct](../../arcadia-editions-modulith-api/catalog-products-domain-model.zdl#ProductCatalogService.publishProduct)`.

<a id="dos-r4"></a>
**DOS-R4 (partial: the server finds the files; adding one by hand from the screen is DOSSIER/7; changes with [DOS-R41](#dos-r41), 2027-01-01). Use cases are found by convention, and any file can be added by hand.** The convention is a `use-cases/` folder beside the folder of the flows. A **+** button adds files from anywhere in the workspace. The architecture manifest does not declare them for now. Without use cases, the dossier starts at the flows.

<a id="one-document"></a>
## One document for everybody, 2027-01-01

Decided by the owner on 2027-01-01 after reading the dossier of Pista Aberta: for architects, the whole project gave 7,928 lines and 107 diagrams, and nobody could use it. Work: [DOSSIER/26 to DOSSIER/30](../work/backlog.md#dossier-one-document).

<a id="dos-r34"></a>
**DOS-R34 (proposed; approved by the owner). There is one short document, without presets, to read a spec and approve it.** Stakeholders and architects read the same one. It has no blueprints, tables of fields or class diagrams: the design is behind its links ([DOS-R36](#dos-r36)).

<a id="dos-r35"></a>
**DOS-R35 (proposed; approved by the owner). It always has the same parts, in this order:**

| | Part | Diagrams |
| --- | --- | --- |
| 1 | goal of the iteration, and what is left out | |
| 2 | use cases: actor, goal, outcomes, event models and the *Design* line | event models |
| 3 | guarantees: what and why it matters, with a link to the contract | |
| 4 | flows: steps and ends | none; in VS Code, a link to its sequence diagrams |
| 5 | lifecycles of the aggregates | states |
| 6 | glossary, only the terms that appear | |
| 7 | ADRs, only title and link | |
| | *Design* annex, only in an export that asks for it ([DOS-R37](#dos-r37)) | what was chosen |

- A part with nothing is left out. Parts 1 and 3 are only in the dossier of an iteration.
- **ADRs:** in an iteration, those that the iteration, its use cases or its contract link to. In a project, all those of the key `adrs`. *Example:* in iteration 01 of Pista Aberta only 0006 appears. ADR 0001, about the occupancy of a slot, does not until somebody links it: who writes the iteration knows which decisions there are to approve.
- *Agent's details:* the *Design* line goes by commands, aggregates, entities and events, and a name that is in two contexts says which one in brackets. An event model that two use cases have is drawn in the first one, and the other links to it. The rules, the systems and the alternative paths of a flow are not told.
- In a project, the flows and the lifecycles are all those of its spec, also the ones that no use case reaches (*agent's detail, from [DOS-R33](#dos-r33)*).

<a id="dos-r36"></a>
**DOS-R36 (proposed; approved by the owner). Each use case has a *Design* line, with a link to each element that it reaches.** Always in view. What it reaches is what [DOS-R7](#dos-r7) and [DOS-R26](#dos-r26) say: commands, their aggregates and events. *Example:*

> **Design:** `bookSlot` · `Booking` · `SlotOccupancy` · `BookingConfirmed`

A click in VS Code opens ZDL Diagrams ([MP-R25](../zenwave-platform-vscode/model-preview.md#mp-r25)) to the side, with that element chosen. In an exported file it goes to the ZDL at its line, as the other links do ([DOS-R28](#dos-r28)). There is one link for each name, with no icons or menu. Where ZDL Diagrams is not available, the click opens the ZDL at its line (*agent's detail*).

<a id="dos-r37"></a>
**DOS-R37 (proposed; approved by the owner). HTML is the main export, and the design can be added to it.** Markdown is the secondary one, for agents, wikis and pull requests: nothing says that its diagrams are drawn everywhere, and it has no features of its own. The *Export* menu of the page ([DOS-R33](#dos-r33)) also has *Export design*, off by default, with four boxes under it:

- [x] aggregates and states
- [ ] commands
- [ ] events
- [ ] APIs

It adds an annex at the end of either format, with what the use cases reach and each element once. The names of the *Design* line that are in the annex go to it, and the others to the ZDL. The rest of the document is the same with any of them.

*Agent's details:* an aggregate has its class diagram, and a link to its lifecycle, which is already in the document. A command and an event have their class diagram. There are no tables of fields; an entity outside an aggregate has no diagram of its own. The box *APIs* writes a table without diagrams, from the annotations of the ZDL: method, URL and command; event, channel and topic. In an iteration the annex has only what its use cases reach. In a project it has all its models, as its flows and lifecycles, so that a project without use cases has an annex too. The names of the files lose the reader: `01-first-version-dossier.html`, `dossier.html`. The HTML still opens every collapsed block when it is printed.

<a id="dos-r38"></a>
**DOS-R38 (proposed; approved by the owner). The screen is an index beside the live preview, and nothing is chosen or saved.** There is no tree of checks and no `*.dossier.json`. Two people who open the same iteration at the same commit see the same. What is missing or too much is corrected in the iteration. The problems stay in a panel below the index, as today below the tree, and never in the document.

Files `*.dossier.json` that exist are not migrated or opened with a view: they are deleted by hand.

<a id="dos-r39"></a>
**DOS-R39 (proposed; approved by the owner). *Open Spec Dossier* opens the one of an iteration or of the project, and creates no file.**

| From | Opens |
| --- | --- |
| welcome page, row of an iteration, beside its Spec Tour | that iteration |
| welcome page, top | the project |
| title bar and tab of a file of [`iterations`](project-spec.md#ps-r13) | that iteration |
| tab of `project.md` | the project |
| palette | the one of the open file; otherwise a list with the project and its iterations |

It is not in ZFL or ZDL files. An iteration without links to use cases has no dossier and no button. The project has one because no project has to have iterations ([PS-R12](project-spec.md#ps-r12)).

<a id="dos-r40"></a>
**DOS-R40 (proposed; approved by the owner). After a correction, one can read only what changed.** It is the comparison of [DOS-R14](#dos-r14) and [DOS-R15](#dos-r15), and is never made without being asked for.

- *Changes since* goes first. *New* and *Changed* are also on each use case and on the names of its *Design* line.
- Only what belongs to the dossier counts. *Example:* a change in a command that the iteration does not reach is not there.
- It proposes the last tag `baseline/<id>-<n>` of the iteration ([PS-R13](project-spec.md#ps-r13)); any other tag or commit can be chosen. Between two drafts there is no such tag, and the exported dossier says its commit ([DOS-R13](#dos-r13)). A project has no tag to propose (*agent's detail*).

<a id="dos-r41"></a>
**DOS-R41 (proposed; approved by the owner). Its files are those of the `spec` block.** The guarantees come from the file that `contract` names ([PS-R14](project-spec.md#ps-r14)), and the glossary and the ADRs from `glossary` and `adrs` ([PS-R16](project-spec.md#ps-r16)). Without the block, they are found by convention as in [DOS-R23](#dos-r23). No file is added by hand.

<a id="dos-r42"></a>
**DOS-R42 (proposed; agent's detail). The request and the messages lose the selection.** It changes [DOS-R24](#dos-r24) and [DOS-R25](#dos-r25).

- `zenwave/dossier`: `textDocument` is the iteration or `project.md`. `selection` and `action` go out, in the params and in the result. `design?: { aggregates, commands, events, apis }` asks for the annex, and without it there is none.
- The page: `check`, `full`, `preset`, `order`, `addFiles` and `removeFile` go out. To export with the design, the page asks the host for the document with those boxes, and the preview does not change.
- A link to an element is a normal link to its file at its line, with a title that says what it is: the kind, a space and its exact name in that file. No other link of the document has a title. In an export it is the same link, and the title is its tooltip; a name that is in the annex links to its heading there, without title. *Example:*

  ```markdown
  **Design:** [`bookSlot`](models/bookings.zdl#L27 "Command BookingService.bookSlot") · [`Booking`](models/bookings.zdl#L8 "Aggregate Booking")
  ```

  | Kind | Name | A click opens |
  | --- | --- | --- |
  | `Command` | `Service.method`, or `Aggregate.command` | ZDL Diagrams |
  | `Aggregate`, `Entity`, `Event` | its name | ZDL Diagrams |
  | `Flow` | its name; it is on the *Design* line of each flow | its sequence diagrams |
- The protocol of the page goes up one version.

**Discarded: a renderer of our own for class diagrams**, in Kotlin, and its trial (owner, 2027-01-01). The document has none on the screen, and a click draws one: 0.36 s on average and 1 s the worst, measured in Brave. Look at it again only if one diagram takes more than 2 s in a real project, and try first to simplify that diagram.

<a id="document"></a>
## The document

<a id="dos-r5"></a>
**DOS-R5 (exists; changes with [DOS-R34](#dos-r34) and [DOS-R35](#dos-r35), 2027-01-01). The document goes by layers, and shows each thing once.** Use cases, then business flows, then one blueprint per bounded context, plus the glossary and the ADRs. A use case links to the flows and elements that implement it, and a blueprint links back to the use cases that use it. *Example:* two use cases that touch `OrdersCheckout` link to the same blueprint; it is not repeated under each one.

<a id="dos-r6"></a>
**DOS-R6 (exists; changes with [DOS-R35](#dos-r35), 2027-01-01). The first order is the order of the story.** Use cases go in the order they were chosen. Contexts and commands go as they take part in the happy path, then those only in alternative paths. The user can change the order of the parts and of what is inside them. *Example:* Arcadia's place order gives Orders, Inventory, Payments, Fulfillment, Notifications.

<a id="dos-r7"></a>
**DOS-R7 (exists; changes with [DOS-R36](#dos-r36), 2027-01-01). Single elements are chosen, and a whole context can be.** Choosing a use case checks its flows and, in each context, only what they touch: commands, their aggregates, events and rules. The rest is listed unchecked. A command brings only the aggregates it touches, and all those of its service when the model does not say which (owner, 2026-12-24). *Example:* in `service S for (Order, Invoice)`, a command that returns `Order` brings only `Order`. *Full blueprint* checks the whole ZDL, and elements can then be unchecked. With the architects preset, each context says in one line what was left out.

<a id="dos-r8"></a>
**DOS-R8 (exists; superseded by [DOS-R34](#dos-r34) and [DOS-R35](#dos-r35), 2027-01-01). A preset is an order and a first set of checks. It hides nothing.** Both presets come from the same commit.

| Preset | Order |
| --- | --- |
| Stakeholders | goal of the iteration and what is left out; use cases with their event models; guarantees, in brief; glossary; flows, with steps, ends and rules checked, flowchart and sequence available; lifecycles of the aggregates; blueprints, unchecked |
| Architects | goal of the iteration and what is left out; use cases with their event models; guarantees; flows, with their sequence, ends and rules; blueprints, with APIs, aggregates, commands, events, rules and diagrams; ADRs; glossary |

The iteration and its guarantees are only in a dossier made from an iteration ([DOS-R30](#dos-r30)).

<a id="dos-r9"></a>
**DOS-R9 (exists; changes with [DOS-R35](#dos-r35), 2027-01-01). The happy path can be shown as steps.** A numbered list with the actor, the commands in order and the end, without services or channels. A step has the description of the ZFL when there is one. The sequence diagram stays as another block.

<a id="dos-r10"></a>
**DOS-R10 (exists). The text comes from the spec, and nothing is invented.** Descriptions come from the Markdown and the models, in the language they were written in. An element without a description has none. The fixed texts are in English only. *Example:* an aggregate `Order` without a comment shows its name, never "The order aggregate".

<a id="dos-r11"></a>
**DOS-R11 (exists). Names are exact, except where the document decides to humanize one.** The user does not configure it. The places are decided in one point of the code, easy to change, because they will be found by reading real dossiers. The selection screen never humanizes. *Example:* a section title may say "Place order flow", while a command is always `startOrderCheckout`. So the first stakeholders' dossiers will show code names such as `stockGone`.

<a id="dos-r12"></a>
**DOS-R12 (exists; changes with [DOS-R35](#dos-r35), 2027-01-01). There is one glossary for the dossier, sorted, with what was selected.** A term that is in two contexts appears twice, each with its context. The definitions of `GLOSSARY.md` go first when it exists. The fields and their types stay in the blueprint. An enum or another type goes with the elements that show it: checking one of them checks it (exists in `dsl-docs`). *Example:* `BookingChannel` is in the glossary when `Booking` is.

<a id="dos-r13"></a>
**DOS-R13 (partial: the document writes what the caller gives; reading git is DOSSIER/7). The document says exactly what it came from.** It lists the repository and commit of each source, because the models may live in several repositories. It is marked *Draft* when any source has uncommitted changes. The dossier creates no tags: approving is tagging each listed repository.

<a id="dos-r20"></a>
**DOS-R20 (partial: the HTML export is DOSSIER/7; superseded by [DOS-R34](#dos-r34) and [DOS-R37](#dos-r37), 2027-01-01). The fields of an aggregate are a collapsed block.** The class diagram goes first, then the lifecycle, both in view (owner, 2026-12-30), and the table of fields opens with a click, as HTML `<details>` inside the Markdown. The summary gives the name and the number of fields, in plain text on one line, as the preview needs ([MP-R21](../zenwave-platform-vscode/model-preview.md#mp-r21)). The HTML export opens every block when it is printed, so the PDF loses nothing. *Example:* "Fields of Order (13)".

<a id="dos-r21"></a>
**DOS-R21 (exists; superseded by [DOS-R34](#dos-r34) and [DOS-R37](#dos-r37), 2027-01-01). Each event has its own entry.** In view: its description, the commands that emit it, channel, topic and key, and its class diagram. Its fields are a collapsed block, as in [DOS-R20](#dos-r20), with the types inside it. Channel, topic and key come from the `@asyncapi` of the event in the ZDL. What the ZDL does not say is left out, without a warning. *Example:* `@asyncapi({channel: "stock-unavailable", topic: "orders.stock-unavailable", key: orderId})` gives the three lines; without `key`, there is no Key line.

<a id="dos-r22"></a>
**DOS-R22 (exists; superseded by [DOS-R34](#dos-r34) and [DOS-R37](#dos-r37), 2027-01-01). Each command has its own entry.** In view: its description, what triggers it (the method and URL, or the event it listens to), the commands it calls, and links to the events it emits. Its input and its output are collapsed blocks of fields. An output that is an aggregate of the document is a link to it instead, so its fields are not repeated ([DOS-R5](#dos-r5)), and an input without a type, such as `id`, is one line (both *agent's detail*). *Example:* `confirmOrder` is triggered by the event `PaymentAuthorized`, and links to `OrderConfirmed` and `OrderConfirmationRejected`.

<a id="dos-r26"></a>
**DOS-R26 (exists; changes with [DOS-R36](#dos-r36), 2027-01-01). The event model of a use case goes under it.** A use case links to an event model, a Markdown file with an `eventmodeling` diagram, or to one heading of it. Its diagram is drawn in the use case, in both presets. When two use cases link to the same one, it is drawn in the first and linked from the other. The commands, queries and events of the diagram count as reached by the use case, as if it linked to them. *Example:* `[citizen-booking: Book a slot](../eventmodeling/citizen-booking.md#book-a-slot)` draws that diagram and checks `bookSlot` and `BookingConfirmed`.

<a id="dos-r27"></a>
**DOS-R27 (exists). A command of an API that no use case reaches is a warning.** One warning for each ZDL, with the names, and only when the dossier has use cases and is not of an iteration, which does not have to reach everything. *Example:* "no use case reaches `FacilityCatalogService.updateBookableUnit`".

<a id="dos-r28"></a>
**DOS-R28 (exists; changes with [DOS-R36](#dos-r36), 2027-01-01). Everything links to its source.** Each use case, event model, flow, context, aggregate, entity, command, event and ADR links to its file: at its line in a ZDL or a ZFL, at its heading in Markdown. A link of the model of a use case goes to its section of the document, and to the file when that section is not there. In VS Code the links open the file. When exporting, the user chooses where they go: GitHub at a tag or a branch, each file in its own repository; relative paths; or no links. *Example:* `models/bookings.zdl#L40` becomes `https://github.com/<owner>/<repository>/blob/v1.0.0/docs/models/bookings.zdl#L40`.

<a id="dos-r29"></a>
**DOS-R29 (exists; superseded by [DOS-R35](#dos-r35) and [DOS-R37](#dos-r37), 2027-01-01). The diagrams of each preset are chosen in the tree.** There is no button for all of them. A class diagram with more than 40 types starts unchecked, because it cannot be read (*agent's detail*). In the preview, *Copy Mermaid* on a diagram copies its source (owner, 2026-12-30).

| Diagram | Stakeholders | Architects |
| --- | --- | --- |
| Event model | yes | yes |
| Lifecycle of an aggregate | yes, in a section of its own | yes, in its blueprint |
| Class diagram of an aggregate | available | yes |
| Class diagram of a command | available | yes, collapsed |

<a id="dos-r30"></a>
**DOS-R30 (exists; changes with [DOS-R39](#dos-r39) and [DOS-R41](#dos-r41), 2027-01-01). A dossier can be made from one file, which sets its scope.** The dossier remembers the file, in `from`, so what is added to it later is in the dossier, already checked; what someone unchecked stays unchecked.

| File | Scope |
| --- | --- |
| `docs/project.md` | the whole spec: the files of its [`spec:` block](project-spec.md#ps-r2), with the glossary and the ADRs of its repository. Without the block, the ones found by convention |
| `iteration.md` | the goal of the iteration, its use cases in that order, what is left out, and the guarantees of its `verification-contract.md` |

A use case that the iteration takes only in part says which outcomes. *Example:* with `outcomes 3, 4` the outcomes are numbered, and a line says "In this iteration: outcomes 3, 4". An event model of the project that no use case links to is a warning, because the document does not have it (*agent's detail*). Only the dossier of an iteration has the goal, what is left out and the guarantees: for stakeholders each guarantee and why it matters, for architects all of it.

<a id="dos-r31"></a>
**DOS-R31 (exists; superseded by [DOS-R39](#dos-r39), 2027-01-01). The user sees it as *Spec Dossier*, and one command opens it.** *Open Spec Dossier* opens the dossier made from that file, or creates it when there is none, beside the file and without asking for a name (owner, 2026-12-30). It is in the ZenWave menu of the title bar for ZFL and ZDL, as the ZenWave icon of the title bar for `iteration.md`, and in the menu of the tab for all of them. A use case has none, and `project.md` has it in its [welcome page](project-spec.md#ps-r9) and in the menu of its tab (owner, 2027-01-01). It is not in the menus of the explorer, the text or the preview of Markdown (owner, 2026-12-30). When several dossiers were made from the file, it asks which one. From the palette, without such a file in view, it lists the dossiers of the workspace (*agent's detail*).

<a id="dos-r32"></a>
**DOS-R32 (exists). A source is named by its whole path from the root of its repository** (owner, 2026-12-30). *Example:* `Source: docs/usecases/04-offer-a-facility.md`, and not `04-offer-a-facility.md`. The root is the nearest folder with `.git`; without one, the repository of `project.md` or the folder of the workspace. A file of another repository is named from there too: `../arcadia-editions-modulith-api/orders.zdl` (*agent's detail*). The link stays relative to the document.

<a id="dos-r33"></a>
**DOS-R33 (decided by the owner, 2027-01-01, after trying it; exists, in VS Code local; changes with [DOS-R34](#dos-r34) and [DOS-R37](#dos-r37), 2027-01-01). What changes in the dossier.** Work: [DOSSIER/22 to DOSSIER/25](../work/backlog.md#trial-35).

- The dossier of a project starts with everything checked, because it is the whole spec. The one of an iteration, only with what belongs to its context, as [DOS-R7](#dos-r7) says. It changes [DOS-R30](#dos-r30).
- The section of lifecycles is only for stakeholders. For architects they are with their aggregate. It changes [DOS-R8](#dos-r8).
- Exporting does not ask with the native list of the editor. *Export* is a menu of the page itself, where one chooses the format and where the links go; then only the dialog to save opens. GitHub is offered when a repository of the dossier is there, with the branch that is open and the tags, or another name that one types. It changes [DOS-R28](#dos-r28).
- The suggested name says whose it is: `01-first-version-dossier-stakeholders.md` for an iteration, `dossier-stakeholders.md` for a project, and the name of the dossier file before it for any other.
- There is no dossier of one use case ([DOS-R30](#dos-r30)).

*Answered the same day:* architects have the same live preview as everybody, because the document is short ([DOS-R34](#dos-r34)).

## Changes since a version

<a id="dos-r14"></a>
**DOS-R14 (partial: `dsl-docs` writes it; choosing the version is DOSSIER/8; changes with [DOS-R40](#dos-r40), 2027-01-01). A dossier can mark what changed since a tag or a commit.** The base is optional and is chosen when generating, not saved in the selection. The current files are compared with it, uncommitted changes included. The document then starts with *Changes since `<base>`*, with links, and marks each changed element *New* or *Changed*. What was removed appears only in that section.

<a id="dos-r15"></a>
**DOS-R15 (exists). The comparison is of models, by element.** The elements are use cases, flows, commands, aggregates, events and rules. It is not word by word, and a change of format alone does not count. A description does count, because the document prints it. A file that one of the two versions cannot give, because it is broken or its repository has no such version, is named in the section as not compared, so nobody reads silence as "no change" (*agent's detail*).

## The screen and its file

<a id="dos-r16"></a>
**DOS-R16 (partial: the page exists in vistas; VS Code is DOSSIER/7; superseded by [DOS-R38](#dos-r38), 2027-01-01). The screen is the outline of the document beside its live preview.** The outline is one tree with checks, in the order of the document, and dragging changes the order. Selecting a use case highlights what belongs to it in the other parts. *Example:* checking "Place an order" checks `PlaceOrderFlow`, and `startOrderCheckout` under `OrdersCheckout`.

<a id="dos-r17"></a>
**DOS-R17 (proposed; superseded by [DOS-R38](#dos-r38), 2027-01-01). The selection is saved in a versioned file, `*.dossier.json`.** It holds the preset, the chosen elements, their order and the files added by hand, and no text of the document. VS Code opens it with the screen.

<a id="dos-r18"></a>
**DOS-R18 (partial: showing the marks and warnings is DOSSIER/6; superseded by [DOS-R38](#dos-r38), 2027-01-01). A selection survives changes in the models.** New elements show unchecked and marked as new, except in a context with *Full blueprint*, where they are included. An element that no longer exists is a warning, never an error. Warnings are shown to the user and are not written in the document.

<a id="dos-r19"></a>
**DOS-R19 (proposed; superseded by [DOS-R37](#dos-r37), 2027-01-01). It exports Markdown and one HTML file.** The HTML has the diagrams already drawn and needs no other file, so it can be sent to someone without VS Code. A PDF is made by printing it from the browser.

<a id="how-the-parts-talk"></a>
## How the parts talk

<a id="dos-r23"></a>
**DOS-R23 (exists; the owner approved the convention 2026-12-24, the details are an agent's; changes with [DOS-R41](#dos-r41), 2027-01-01). The server finds the files of a dossier.** Paths and ids are relative to the folder of the dossier file. In the workspace folder that holds it, the server takes every `.zfl`, the Markdown files of a `use-cases/` folder beside a folder with a `.zfl`, `GLOSSARY.md` and `docs/adr/*.md`. It adds the models that the flows name with `@zdl` and that the use cases link to, also in another repository, and the files added by hand. It also takes the event models that the use cases link to, and the ZDLs that their diagrams name (DOSSIER/15). An API needs no file: it comes from the annotations of the ZDL. Text open in the editor goes before the one on disk. A file that is named and is not there is a warning. *Example:* with `use-cases/place-an-order.md` beside `business-flows/`, a new `arcadia.dossier.json` offers that use case without adding anything.

<a id="dos-r24"></a>
**DOS-R24 (exists; agent's detail; changes with [DOS-R42](#dos-r42), 2027-01-01). One request serves the screen, and the server keeps no state of it.** `zenwave/dossier`, announced in `capabilities.experimental.customRequests` ([decision 0002](../decisions/0002-server-advertises-its-requests.md)):

| | Fields |
| --- | --- |
| params | `textDocument: { uri }`, the dossier file, which may not exist yet; `selection?`, its JSON object, unsaved changes included; at most one `action?`: `{ check: { id, checked } }`, `{ full: { id, full } }` or `{ preset }`; `title?`, `date?`, `versions?` ([DOS-R13](#dos-r13)); `since?`: `{ label, files: [{ path, text }], missing?: [path] }`, the version to compare with ([DOS-R14](#dos-r14)), read from git by the client, where `missing` are the files of a repository that has no such version; `document?`, `false` to skip the Markdown; `candidates?`, the URIs of the files the client found, which replace the listing of folders where the server cannot list them, as on the web |
| result | `selection`, after the action; `outline: { parts, problems }`; `document?: { content, problems }`; `sources: [{ path, uri, kind }]`, so the client can read the commit of each |

The shapes are the ones of `dsl-docs` as JSON ([DOS-T1](#dos-t1)). A new order is a `selection` with its `items` in that order. A `selection` that cannot be read is an error of the request, with the reason. So is a dossier file that exists and cannot be read, so that a client never writes the default over it. Without `selection`, the server uses the text of the file, and the default when there is none.

<a id="dos-r25"></a>
**DOS-R25 (proposed; agent's detail; changes with [DOS-R42](#dos-r42), 2027-01-01). The page asks and the host answers.** The page of vistas never talks to the server nor saves files. It draws the Markdown and its diagrams itself, and makes the HTML of the export, because only it has the diagrams drawn ([DOS-R19](#dos-r19)). Every message has the envelope of the other pages of vistas. The host takes only the order from `order`, never the checks, because the page may have changes the server has not answered yet.

| Direction | Messages |
| --- | --- |
| host to page | `state { revision, title, selection, outline, document, sources, since?: { label }, canCompare?, busy? }`; `error { message }` |
| page to host | `compare`, and the host asks with which version; `stopComparing`; `ready`; `check { id, checked }`; `full { id, full }`; `preset { preset }`; `order { items, ordered? }`; `addFiles`; `removeFile { path }`; `openSource { path, fragment? }`, where the fragment is a line, `L12`, or a heading ([DOS-R28](#dos-r28)); `openLink { href }`, for `http(s)` and `mailto`; `export { format: "markdown" or "html", content }` |

<a id="open-questions"></a>
## Open questions

- **DOS-Q1.** What exactly is the path after `#`? Answered by the owner 2026-12-24: the short name, not the internal path of the server (`services.X.methods.y`). In [DOS-R3](#dos-r3).
- **DOS-Q2.** Can VS Code on the web read a base from git? Answered 2026-12-24 by DOSSIER/8: no, the git extension of VS Code does not run there. The comparison is offered only on the desktop.
- **DOS-Q3.** Answered by the owner 2026-12-24, in [DOS-R23](#dos-r23). How are the ADRs, `GLOSSARY.md` and the OpenAPI and AsyncAPI files found? Not discussed. Recommended: the ZDL's own references for the APIs, `GLOSSARY.md` and `docs/adr/` by convention as in zenwave-sdd, and the **+** button.
- **DOS-Q4.** With several repositories, how is the base given? Recommended: one tag that exists in each, as [DOS-R13](#dos-r13) approves them; a repository without it is a warning.
- **DOS-Q5.** What does the box *APIs* write? Answered 2027-01-01: a table without diagrams, in [DOS-R37](#dos-r37).
- **DOS-Q6.** In the dossier of a project, does the annex have only what the use cases reach, or all its models? Answered 2027-01-01: all its models, in [DOS-R37](#dos-r37).
- **DOS-Q7.** Do GitHub and the usual wikis draw the `eventmodeling` diagrams of Mermaid? Not checked. It only changes what the documentation says of the Markdown export.
- **DOS-Q8.** How long does one class diagram take in the webview of VS Code? Only measured in Brave. To measure with DOSSIER/29.
