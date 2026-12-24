# Dossier: brief for the design session

**Status:** answered 2026-12-24 in the design session. The design is in [flows/dossier.md](../flows/dossier.md), which wins over this brief; the tasks are in the [backlog](backlog.md#dossier-tasks). Below the answers, the brief stays as it was written on 2026-12-23.

## Answers, 2026-12-24

| Question | Answer |
| --- | --- |
| DO-Q1, use case | (c): one Markdown file of the spec per use case, with links to the models. [DOS-R1 to DOS-R4](../flows/dossier.md#dos-r1) |
| DO-Q2, reader and presets | Two presets, stakeholders and architects. [DOS-R8](../flows/dossier.md#dos-r8) |
| DO-Q3, block | Single elements from the start, and *Full blueprint*. [DOS-R7](../flows/dossier.md#dos-r7) |
| DO-Q4, own text | No. Only the text of the spec. [DOS-R10](../flows/dossier.md#dos-r10) |
| DO-Q5, glossary | One, with the context of each term. [DOS-R12](../flows/dossier.md#dos-r12) |
| DO-Q6, where it is saved | `*.dossier.json`, versioned. [DOS-R17](../flows/dossier.md#dos-r17) |
| DO-Q7, model changes | Warnings, new elements unchecked, and marks of what changed since a base. [DOS-R18](../flows/dossier.md#dos-r18), [DOS-R14](../flows/dossier.md#dos-r14) |
| DO-Q8, exports | Markdown and one HTML file. [DOS-R19](../flows/dossier.md#dos-r19) |
| DO-Q9, outside VS Code | Nothing in the SDK. `dsl-docs` stays callable as a library; no command line is planned. [Who owns what](../flows/dossier.md#who-owns-what) |
| DO-Q10, the screen | A page in the vistas. [DOS-R16](../flows/dossier.md#dos-r16) |
| DO-Q11, approve | The spec is approved, by tagging its commit. [DOS-R13](../flows/dossier.md#dos-r13) |

## What the owner wants

A document of a system, composed to order from its models:

1. Choose several ZDLs (and ZFLs) and put them in order.
2. For each one, choose which of its blocks appear, and in what order.
3. Save that selection, and generate the document from it.
4. See it in VS Code, and export it as Markdown, HTML, PDF and perhaps Word.

VS Code has the screen to choose and order. dsl-kotlin generates from a JSON, so the same dossier can be made outside VS Code. The analysis would start from use cases: a use case points to a ZFL, or straight to a ZDL. Templates come later.

## What exists (read in the code, 2026-12-23)

- `dsl-docs` (a module of dsl-kotlin) already writes Markdown from ZDL, ZFL, OpenAPI and AsyncAPI, with Mermaid diagrams: `DslDocs.generate` gives a folder of pages, `previewZdl` one page for one ZDL. It takes file contents, reads no files, and gives the same output for the same input.
- The blocks of a ZDL page are separate functions already, in a fixed order: APIs, Services, Aggregates, Rules, Domain events, Commands, Glossary. The pages of a folder add Architecture, Consumes and Calls, which need the other ZDLs.
- The blocks of a flow page: Happy path, Flowchart, Outcomes, Systems, Alternative paths.
- Nobody can choose or order blocks today: `DocsInput` has sources, title, version, date and links.
- VS Code gets previews from the language server (`zenwave/preview`), not from `dsl-docs` ([decision 0020](../decisions/0020-previews-come-from-dsl-docs-through-the-server.md), which already names "a possible dossier"). It renders Markdown and Mermaid locally. A page can be copied as Markdown: [MP-R26](../zenwave-platform-vscode/model-preview.md#mp-r26), proposed.
- The SDK has a plugin that calls `DslDocs` (`DslDocsPlugin`, in `legacy-plugins`), a possible command line route.
- `dsl-docs` is not published to npm.
- **"Use case" does not exist** in ZDL, in ZFL or in these specs. It is a new concept.

## Questions, in the order to answer them

**DO-Q1. What is a use case?** Everything else can be built without it, but it decides what a dossier is made of.
- (a) An entry of the dossier's file: name, text, and the flow or service methods it points to. No language change.
- (b) An annotation or block in ZFL or ZDL. A language change.
- (c) A Markdown file with links to models.
- Recommended: (a) first. Moving it to the language later remains possible, once it is known which data it needs.

**DO-Q2. Who reads the dossier?** Answered 2026-12-23 by the owner: business, to approve it. Architects and developers read the models, the code and the Markdown by hand; a dossier for architects is possible, not a goal. There is no example dossier to copy.

The owner also asked for **presets**: a named choice of blocks and order to start from. Still open:
- Which presets. Recommended: one, *Business approval*, and the user's own saved selections. Others when someone needs them.
- What the business preset holds. Today's blocks mix business and technical content: field types (`Instant`), `POST /orders`, service class names, AsyncAPI channels. Useful as they are: the flow's description, its happy path and its outcomes, the lifecycle of each aggregate, the rules. The glossary would need to lose its types, and the commands their triggers.
- So a block may need a level of detail (business, full), not only to be in or out.

**DO-Q11. What does "approve" mean?** Reading it, or leaving a record: version, date, who approved it, and what changed since the last approved one? Recommended: the document carries the version and the commit of the models; signatures and comparison come later.

**DO-Q3. What is a block?** Whole sections (Services, Aggregates, Glossary), or also one aggregate, one service, one variant of a flow?
- Recommended: whole sections first, with ids that leave room for single elements.

**DO-Q4. Is there text of its own?** An introduction, or paragraphs between blocks, written in the dossier or taken from Markdown files.
- Recommended: yes, a block that points to a Markdown file. Without it people will edit the generated file and lose the edits.

**DO-Q5. One glossary, or one per ZDL?** The first request was "the glossary of these ZDLs".
- Recommended: both as blocks: per ZDL, and one joined and sorted for the dossier. To decide: the same term in two ZDLs.

**DO-Q6. Where is the selection saved?** Recommended: a versioned file in the repository, for example `system.dossier.json`, opened with the visual editor as a `.zfl` opens with the EventFlow. JSON or YAML, and whether the architecture manifest lists it, are open.

**DO-Q7. What happens when a model changes?** A new block, a ZDL that moved, an element that no longer exists.
- Recommended: the file lists what is included. What is missing is a warning in the document's problems, never an error. New blocks show unchecked in the screen.

**DO-Q8. Which export goes first?** Markdown costs nothing extra. HTML needs the diagrams drawn, which the VS Code page already does. PDF can come from printing that HTML. Word needs its own converter, with the diagrams as images.
- Recommended: Markdown and HTML, then PDF, then Word. To check before promising: PDF from VS Code desktop and web without a browser installed.

**DO-Q9. Outside VS Code, who generates?** The SDK plugin (JVM), an npm command line, or both. Recommended: the SDK plugin, since it exists.

**DO-Q10. The screen: in vistas or in the extension?** Recommended: a page in vistas, as the state graph, so IntelliJ and the web can use it.

## A first step that fits every answer

`dsl-docs` accepts an ordered list of sources and, for each, an ordered list of block ids, and returns one Markdown document. Its default gives today's order. The JSON format, the screen and the exports are built on it. It assumes only that sections are blocks (DO-Q3). Built 2026-12-23 on dsl-kotlin `feature/dossier-blocks` (`20e01ae`), experimental, local, not reviewed nor merged: `DslDocs.dossier(entries, title)` and `DslDocs.dossierBlocks(source)`, which lists the blocks a screen can offer. Its example is `dsl-docs/src/commonTest/resources/snapshots/dossier/arcadia-place-order.md`.

What that example shows, for a business reader: the flow's description reads well; the path names are chains of event names (`from StartOrderCheckout → StockReservedResult → …`); titles are code names (`PlaceOrderFlow`); the glossary has types, channels and topics, and most of its descriptions are empty in the models; the fixed texts are in English only.

## Out of this session

Templates and styles, and editing models from the dossier.
