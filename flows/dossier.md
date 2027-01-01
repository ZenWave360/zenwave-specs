# Dossier

<a id="dossier"></a>

A document made from the specs of a system, for a person to read instead of navigating the models. It starts from the use cases and links down to the design that implements them.

**Status:** partial. Redesigned with the owner 2026-12-29 after reading the dossier of a real project: outcomes, event models, links to the sources, order of the presets, and a dossier made from an iteration or a project. 2026-12-24: the document, the server and the page exist in the local develops of dsl-kotlin ([DOS-T1](#dos-t1)), zenwave-lsp and vistas, not published; VS Code (opening the file, the exports and the base of the comparison) is not. Agreed from the design session with the owner of that day. Every rule was agreed there, except the details marked *agent's detail*. The questions of the session and where each answer went are in the [brief](../work/dossier-brief.md).

## What it is for

It supports a spec-driven workflow, where the models are the spec. Two readers approve the same spec from different sides:

| | Stakeholders | Architects |
| --- | --- | --- |
| Question | Did you understand my business? | Is the design correct and complete? |
| Interested in | use cases, glossary, perhaps flowcharts or sequence diagrams | also APIs, aggregates, commands, events, ADRs |

**What is approved is the spec, not the document.** Approving means tagging the commit the dossier came from. The document is disposable: nobody edits or maintains it. Feedback changes the spec, and a new dossier is generated.

**Out:** editing models from the dossier, signatures or a record of who approved, examples with results, templates and styles, a PDF or Word converter, any new function in zenwave-sdk.

<a id="who-owns-what"></a>
## Who owns what

| Repository | Owns |
| --- | --- |
| dsl-kotlin (`dsl-docs`) | reading a use case, the selection tree, the presets, the Markdown document, the comparison of two versions of the models. It reads no files and no git |
| zenwave-lsp | reading the files and serving the requests, as in [decision 0020](../decisions/0020-previews-come-from-dsl-docs-through-the-server.md) |
| zenwave-architectural-vistas | the page with the outline and the preview, reusable in IntelliJ and on the web |
| zenwave-platform-vscode | opening `*.dossier.json`, reading git, saving the exports |
| zenwave-sdd | writing the use cases, in `zenwave-grill-domain` |

zenwave-sdk has no part. Its `DslDocsPlugin` only wraps `dsl-docs` and may be discontinued (owner, 2026-12-24).

## What exists today

<a id="dos-t1"></a>
**DOS-T1.** `DslDocs` of dsl-kotlin has `dossierOutline(input)`, the tree with its checks; `dossierCheck`, `dossierFull` and `dossierPreset`, which return a new selection; `dossier(input)`, the Markdown and its problems; and `dossierRequest(input, action, document)`, which does all of it reading the models once. Everything goes to JSON. The caller gives the text of the files, the version of each repository, the title and the date. Experimental. The dossiers of Arcadia in both presets are the snapshots `snapshots/dossier/arcadia-*.md` of its tests. Merge `c5bb0c1`, local. Read 2026-12-24.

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
**DOS-R4 (partial: the server finds the files; adding one by hand from the screen is DOSSIER/7). Use cases are found by convention, and any file can be added by hand.** The convention is a `use-cases/` folder beside the folder of the flows. A **+** button adds files from anywhere in the workspace. The architecture manifest does not declare them for now. Without use cases, the dossier starts at the flows.

## The document

<a id="dos-r5"></a>
**DOS-R5 (exists). The document goes by layers, and shows each thing once.** Use cases, then business flows, then one blueprint per bounded context, plus the glossary and the ADRs. A use case links to the flows and elements that implement it, and a blueprint links back to the use cases that use it. *Example:* two use cases that touch `OrdersCheckout` link to the same blueprint; it is not repeated under each one.

<a id="dos-r6"></a>
**DOS-R6 (exists). The first order is the order of the story.** Use cases go in the order they were chosen. Contexts and commands go as they take part in the happy path, then those only in alternative paths. The user can change the order of the parts and of what is inside them. *Example:* Arcadia's place order gives Orders, Inventory, Payments, Fulfillment, Notifications.

<a id="dos-r7"></a>
**DOS-R7 (exists). Single elements are chosen, and a whole context can be.** Choosing a use case checks its flows and, in each context, only what they touch: commands, their aggregates, events and rules. The rest is listed unchecked. A command brings only the aggregates it touches, and all those of its service when the model does not say which (owner, 2026-12-24). *Example:* in `service S for (Order, Invoice)`, a command that returns `Order` brings only `Order`. *Full blueprint* checks the whole ZDL, and elements can then be unchecked. With the architects preset, each context says in one line what was left out.

<a id="dos-r8"></a>
**DOS-R8 (exists). A preset is an order and a first set of checks. It hides nothing.** Both presets come from the same commit.

| Preset | Order |
| --- | --- |
| Stakeholders | goal of the iteration and what is left out; use cases with their event models; guarantees, in brief; glossary; flows, with steps, ends and rules checked, flowchart and sequence available; lifecycles of the aggregates; blueprints, unchecked |
| Architects | goal of the iteration and what is left out; use cases with their event models; guarantees; flows, with their sequence, ends and rules; blueprints, with APIs, aggregates, commands, events, rules and diagrams; ADRs; glossary |

The iteration and its guarantees are only in a dossier made from an iteration ([DOS-R30](#dos-r30)).

<a id="dos-r9"></a>
**DOS-R9 (exists). The happy path can be shown as steps.** A numbered list with the actor, the commands in order and the end, without services or channels. A step has the description of the ZFL when there is one. The sequence diagram stays as another block.

<a id="dos-r10"></a>
**DOS-R10 (exists). The text comes from the spec, and nothing is invented.** Descriptions come from the Markdown and the models, in the language they were written in. An element without a description has none. The fixed texts are in English only. *Example:* an aggregate `Order` without a comment shows its name, never "The order aggregate".

<a id="dos-r11"></a>
**DOS-R11 (exists). Names are exact, except where the document decides to humanize one.** The user does not configure it. The places are decided in one point of the code, easy to change, because they will be found by reading real dossiers. The selection screen never humanizes. *Example:* a section title may say "Place order flow", while a command is always `startOrderCheckout`. So the first stakeholders' dossiers will show code names such as `stockGone`.

<a id="dos-r12"></a>
**DOS-R12 (exists). There is one glossary for the dossier, sorted, with what was selected.** A term that is in two contexts appears twice, each with its context. The definitions of `GLOSSARY.md` go first when it exists. The fields and their types stay in the blueprint. An enum or another type goes with the elements that show it: checking one of them checks it (exists in `dsl-docs`). *Example:* `BookingChannel` is in the glossary when `Booking` is.

<a id="dos-r13"></a>
**DOS-R13 (partial: the document writes what the caller gives; reading git is DOSSIER/7). The document says exactly what it came from.** It lists the repository and commit of each source, because the models may live in several repositories. It is marked *Draft* when any source has uncommitted changes. The dossier creates no tags: approving is tagging each listed repository.

<a id="dos-r20"></a>
**DOS-R20 (partial: the HTML export is DOSSIER/7). The fields of an aggregate are a collapsed block.** The class diagram goes first, then the lifecycle, both in view (owner, 2026-12-30), and the table of fields opens with a click, as HTML `<details>` inside the Markdown. The summary gives the name and the number of fields, in plain text on one line, as the preview needs ([MP-R21](../zenwave-platform-vscode/model-preview.md#mp-r21)). The HTML export opens every block when it is printed, so the PDF loses nothing. *Example:* "Fields of Order (13)".

<a id="dos-r21"></a>
**DOS-R21 (exists). Each event has its own entry.** In view: its description, the commands that emit it, channel, topic and key, and its class diagram. Its fields are a collapsed block, as in [DOS-R20](#dos-r20), with the types inside it. Channel, topic and key come from the `@asyncapi` of the event in the ZDL. What the ZDL does not say is left out, without a warning. *Example:* `@asyncapi({channel: "stock-unavailable", topic: "orders.stock-unavailable", key: orderId})` gives the three lines; without `key`, there is no Key line.

<a id="dos-r22"></a>
**DOS-R22 (exists). Each command has its own entry.** In view: its description, what triggers it (the method and URL, or the event it listens to), the commands it calls, and links to the events it emits. Its input and its output are collapsed blocks of fields. An output that is an aggregate of the document is a link to it instead, so its fields are not repeated ([DOS-R5](#dos-r5)), and an input without a type, such as `id`, is one line (both *agent's detail*). *Example:* `confirmOrder` is triggered by the event `PaymentAuthorized`, and links to `OrderConfirmed` and `OrderConfirmationRejected`.

<a id="dos-r26"></a>
**DOS-R26 (exists). The event model of a use case goes under it.** A use case links to an event model, a Markdown file with an `eventmodeling` diagram, or to one heading of it. Its diagram is drawn in the use case, in both presets. When two use cases link to the same one, it is drawn in the first and linked from the other. The commands, queries and events of the diagram count as reached by the use case, as if it linked to them. *Example:* `[citizen-booking: Book a slot](../eventmodeling/citizen-booking.md#book-a-slot)` draws that diagram and checks `bookSlot` and `BookingConfirmed`.

<a id="dos-r27"></a>
**DOS-R27 (exists). A command of an API that no use case reaches is a warning.** One warning for each ZDL, with the names, and only when the dossier has use cases and is not of an iteration, which does not have to reach everything. *Example:* "no use case reaches `FacilityCatalogService.updateBookableUnit`".

<a id="dos-r28"></a>
**DOS-R28 (exists). Everything links to its source.** Each use case, event model, flow, context, aggregate, entity, command, event and ADR links to its file: at its line in a ZDL or a ZFL, at its heading in Markdown. A link of the model of a use case goes to its section of the document, and to the file when that section is not there. In VS Code the links open the file. When exporting, the user chooses where they go: GitHub at a tag or a branch, each file in its own repository; relative paths; or no links. *Example:* `models/bookings.zdl#L40` becomes `https://github.com/<owner>/<repository>/blob/v1.0.0/docs/models/bookings.zdl#L40`.

<a id="dos-r29"></a>
**DOS-R29 (exists). The diagrams of each preset are chosen in the tree.** There is no button for all of them. A class diagram with more than 40 types starts unchecked, because it cannot be read (*agent's detail*). In the preview, *Copy Mermaid* on a diagram copies its source (owner, 2026-12-30).

| Diagram | Stakeholders | Architects |
| --- | --- | --- |
| Event model | yes | yes |
| Lifecycle of an aggregate | yes, in a section of its own | yes, in its blueprint |
| Class diagram of an aggregate | available | yes |
| Class diagram of a command | available | yes, collapsed |

<a id="dos-r30"></a>
**DOS-R30 (exists). A dossier can be made from one file, which sets its scope.** The dossier remembers the file, in `from`, so what is added to it later is in the dossier, already checked; what someone unchecked stays unchecked.

| File | Scope |
| --- | --- |
| `docs/project.md` | the whole spec: the files of its [`spec:` block](project-spec.md#ps-r2), with the glossary and the ADRs of its repository. Without the block, the ones found by convention |
| `iteration.md` | the goal of the iteration, its use cases in that order, what is left out, and the guarantees of its `verification-contract.md` |

A use case that the iteration takes only in part says which outcomes. *Example:* with `outcomes 3, 4` the outcomes are numbered, and a line says "In this iteration: outcomes 3, 4". An event model of the project that no use case links to is a warning, because the document does not have it (*agent's detail*). Only the dossier of an iteration has the goal, what is left out and the guarantees: for stakeholders each guarantee and why it matters, for architects all of it.

<a id="dos-r31"></a>
**DOS-R31 (exists). The user sees it as *Spec Dossier*, and one command opens it.** *Open Spec Dossier* opens the dossier made from that file, or creates it when there is none, beside the file and without asking for a name (owner, 2026-12-30). It is in the ZenWave menu of the title bar for ZFL and ZDL, as the ZenWave icon of the title bar for `iteration.md`, and in the menu of the tab for all of them. A use case has none, and `project.md` has it in its [welcome page](project-spec.md#ps-r9) and in the menu of its tab (owner, 2027-01-01). It is not in the menus of the explorer, the text or the preview of Markdown (owner, 2026-12-30). When several dossiers were made from the file, it asks which one. From the palette, without such a file in view, it lists the dossiers of the workspace (*agent's detail*).

<a id="dos-r32"></a>
**DOS-R32 (exists). A source is named by its whole path from the root of its repository** (owner, 2026-12-30). *Example:* `Source: docs/usecases/04-offer-a-facility.md`, and not `04-offer-a-facility.md`. The root is the nearest folder with `.git`; without one, the repository of `project.md` or the folder of the workspace. A file of another repository is named from there too: `../arcadia-editions-modulith-api/orders.zdl` (*agent's detail*). The link stays relative to the document.

<a id="dos-r33"></a>
**DOS-R33 (decided by the owner, 2027-01-01, after trying it; exists, in VS Code local). What changes in the dossier.** Work: [DOSSIER/22 to DOSSIER/25](../work/backlog.md#trial-35).

- The dossier of a project starts with everything checked, because it is the whole spec. The one of an iteration, only with what belongs to its context, as [DOS-R7](#dos-r7) says. It changes [DOS-R30](#dos-r30).
- The section of lifecycles is only for stakeholders. For architects they are with their aggregate. It changes [DOS-R8](#dos-r8).
- Exporting does not ask with the native list of the editor. *Export* is a menu of the page itself, where one chooses the format and where the links go; then only the dialog to save opens. GitHub is offered when a repository of the dossier is there, with the branch that is open and the tags, or another name that one types. It changes [DOS-R28](#dos-r28).
- The suggested name says whose it is: `01-first-version-dossier-stakeholders.md` for an iteration, `dossier-stakeholders.md` for a project, and the name of the dossier file before it for any other.
- There is no dossier of one use case ([DOS-R30](#dos-r30)).

*Still open:* whether architects have a live preview at all. The owner sees the sense of exporting theirs, to take it offline, and not of reading it live while it can be navigated.

## Changes since a version

<a id="dos-r14"></a>
**DOS-R14 (partial: `dsl-docs` writes it; choosing the version is DOSSIER/8). A dossier can mark what changed since a tag or a commit.** The base is optional and is chosen when generating, not saved in the selection. The current files are compared with it, uncommitted changes included. The document then starts with *Changes since `<base>`*, with links, and marks each changed element *New* or *Changed*. What was removed appears only in that section.

<a id="dos-r15"></a>
**DOS-R15 (exists). The comparison is of models, by element.** The elements are use cases, flows, commands, aggregates, events and rules. It is not word by word, and a change of format alone does not count. A description does count, because the document prints it. A file that one of the two versions cannot give, because it is broken or its repository has no such version, is named in the section as not compared, so nobody reads silence as "no change" (*agent's detail*).

## The screen and its file

<a id="dos-r16"></a>
**DOS-R16 (partial: the page exists in vistas; VS Code is DOSSIER/7). The screen is the outline of the document beside its live preview.** The outline is one tree with checks, in the order of the document, and dragging changes the order. Selecting a use case highlights what belongs to it in the other parts. *Example:* checking "Place an order" checks `PlaceOrderFlow`, and `startOrderCheckout` under `OrdersCheckout`.

<a id="dos-r17"></a>
**DOS-R17 (proposed). The selection is saved in a versioned file, `*.dossier.json`.** It holds the preset, the chosen elements, their order and the files added by hand, and no text of the document. VS Code opens it with the screen.

<a id="dos-r18"></a>
**DOS-R18 (partial: showing the marks and warnings is DOSSIER/6). A selection survives changes in the models.** New elements show unchecked and marked as new, except in a context with *Full blueprint*, where they are included. An element that no longer exists is a warning, never an error. Warnings are shown to the user and are not written in the document.

<a id="dos-r19"></a>
**DOS-R19 (proposed). It exports Markdown and one HTML file.** The HTML has the diagrams already drawn and needs no other file, so it can be sent to someone without VS Code. A PDF is made by printing it from the browser.

<a id="how-the-parts-talk"></a>
## How the parts talk

<a id="dos-r23"></a>
**DOS-R23 (exists; the owner approved the convention 2026-12-24, the details are an agent's). The server finds the files of a dossier.** Paths and ids are relative to the folder of the dossier file. In the workspace folder that holds it, the server takes every `.zfl`, the Markdown files of a `use-cases/` folder beside a folder with a `.zfl`, `GLOSSARY.md` and `docs/adr/*.md`. It adds the models that the flows name with `@zdl` and that the use cases link to, also in another repository, and the files added by hand. It also takes the event models that the use cases link to, and the ZDLs that their diagrams name (DOSSIER/15). An API needs no file: it comes from the annotations of the ZDL. Text open in the editor goes before the one on disk. A file that is named and is not there is a warning. *Example:* with `use-cases/place-an-order.md` beside `business-flows/`, a new `arcadia.dossier.json` offers that use case without adding anything.

<a id="dos-r24"></a>
**DOS-R24 (exists; agent's detail). One request serves the screen, and the server keeps no state of it.** `zenwave/dossier`, announced in `capabilities.experimental.customRequests` ([decision 0002](../decisions/0002-server-advertises-its-requests.md)):

| | Fields |
| --- | --- |
| params | `textDocument: { uri }`, the dossier file, which may not exist yet; `selection?`, its JSON object, unsaved changes included; at most one `action?`: `{ check: { id, checked } }`, `{ full: { id, full } }` or `{ preset }`; `title?`, `date?`, `versions?` ([DOS-R13](#dos-r13)); `since?`: `{ label, files: [{ path, text }], missing?: [path] }`, the version to compare with ([DOS-R14](#dos-r14)), read from git by the client, where `missing` are the files of a repository that has no such version; `document?`, `false` to skip the Markdown; `candidates?`, the URIs of the files the client found, which replace the listing of folders where the server cannot list them, as on the web |
| result | `selection`, after the action; `outline: { parts, problems }`; `document?: { content, problems }`; `sources: [{ path, uri, kind }]`, so the client can read the commit of each |

The shapes are the ones of `dsl-docs` as JSON ([DOS-T1](#dos-t1)). A new order is a `selection` with its `items` in that order. A `selection` that cannot be read is an error of the request, with the reason. So is a dossier file that exists and cannot be read, so that a client never writes the default over it. Without `selection`, the server uses the text of the file, and the default when there is none.

<a id="dos-r25"></a>
**DOS-R25 (proposed; agent's detail). The page asks and the host answers.** The page of vistas never talks to the server nor saves files. It draws the Markdown and its diagrams itself, and makes the HTML of the export, because only it has the diagrams drawn ([DOS-R19](#dos-r19)). Every message has the envelope of the other pages of vistas. The host takes only the order from `order`, never the checks, because the page may have changes the server has not answered yet.

| Direction | Messages |
| --- | --- |
| host to page | `state { revision, title, selection, outline, document, sources, since?: { label }, canCompare?, busy? }`; `error { message }` |
| page to host | `compare`, and the host asks with which version; `stopComparing`; `ready`; `check { id, checked }`; `full { id, full }`; `preset { preset }`; `order { items, ordered? }`; `addFiles`; `removeFile { path }`; `openSource { path, fragment? }`, where the fragment is a line, `L12`, or a heading ([DOS-R28](#dos-r28)); `openLink { href }`, for `http(s)` and `mailto`; `export { format: "markdown" or "html", content }` |

## Open questions

- **DOS-Q1.** What exactly is the path after `#`? Answered by the owner 2026-12-24: the short name, not the internal path of the server (`services.X.methods.y`). In [DOS-R3](#dos-r3).
- **DOS-Q2.** Can VS Code on the web read a base from git? Not checked. Until it is, the comparison is offered only where it can be read.
- **DOS-Q3.** Answered by the owner 2026-12-24, in [DOS-R23](#dos-r23). How are the ADRs, `GLOSSARY.md` and the OpenAPI and AsyncAPI files found? Not discussed. Recommended: the ZDL's own references for the APIs, `GLOSSARY.md` and `docs/adr/` by convention as in zenwave-sdd, and the **+** button.
- **DOS-Q4.** With several repositories, how is the base given? Recommended: one tag that exists in each, as [DOS-R13](#dos-r13) approves them; a repository without it is a warning.
