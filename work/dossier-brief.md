# Dossier: brief for the design session

**Status:** brief written 2026-12-23 from the owner's request of the same day. Nothing here is decided. The recommendations are the agent's.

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

**DO-Q2. Who reads the dossier?** Business, architects or developers? It decides the default blocks and how much detail each has. An example of a dossier you have written by hand would answer most of this.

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

`dsl-docs` accepts an ordered list of sources and, for each, an ordered list of block ids, and returns one Markdown document. Its default gives today's order. The JSON format, the screen and the exports are built on it. It assumes only that sections are blocks (DO-Q3), so it can start when that answer is yes.

## Out of this session

Templates and styles, and editing models from the dossier.
