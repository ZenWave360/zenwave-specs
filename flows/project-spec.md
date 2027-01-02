# The spec of a project

<a id="project-spec"></a>

**Status:** rules approved by the owner on 2026-12-30, from their answers of 2026-12-27. The file is `docs/project.md` since 2026-12-29; it was `docs/zenwave-sdd-overlay.md`, and that name is not kept anywhere. Built in the editor: the block is read and its mistakes are marked in the file ([PS-R3](#ps-r3)), and [dossiers](dossier.md#dos-r30), [navigation maps](navigation-map.md#nav-r22), event models, ZDLs and flows use its files ([PS-R5](#ps-r5)). Private repositories are read with the credentials of the user ([PS-R10](#ps-r10)). The linter of zenwave-sdk does it too, with `projectFile`, from 2.12.1, and the template, the skills and `lint-zdl.sh` of zenwave-sdd use the block. On 2027-01-01 the owner approved how a project describes its iterations, its glossary and its ADRs ([PS-R12](#ps-r12) to [PS-R17](#ps-r17), and the last part of [PS-R2](#ps-r2) and [PS-R9](#ps-r9)). The editor does it, locally; **the linter and the skills do not yet**, so a project that writes one of the new keys fails its lint. Work: [SYS/1](../work/backlog.md#system-files).

## What it is

Open the repository of an implementation, and the editor, the linter and the agents reach its whole spec: use cases, event models, ZDLs, ZFLs and API contracts, also when they are in other repositories.

The global manifest, `zenwave-architecture.yml`, says what exists. It is not of one implementation, so it does not say what the open one uses. The project says it, in a block at the top of `docs/project.md`.

## Who owns what

| Repository | Owns |
| --- | --- |
| dsl-kotlin | reading the block and its errors; choosing among the files it gives |
| zenwave-lsp | finding each file, on disk or by its address, and telling the client which ones it used |
| zenwave-sdk | the same for the `Lint` plugin |
| VS Code | showing the list, and opening what is remote |
| zenwave-sdd | the template of `project.md`, and the skills that read it |

## Where each document lives

<a id="ps-r1"></a>
### PS-R1 (proposed). A use case, an event model or a ZFL belongs to the domain that runs its first command

It is a convention for projects spread over repositories; no tool checks it. The queries that come before do not count. The domain has one repository for these files, made when there is something to keep, and the ZDLs and API contracts stay with their service. A repository of architecture keeps only what is of no domain: the manifest, the global decisions and the conventions.

*Example:* a customer looks at the catalog and orders. The first command is `startOrderCheckout`, so the event model is in `orders-domain`.

A system with all its domains in one repository, such as a modulith, keeps its own copy beside its ZDLs. Two systems with the same process have two ZFLs, each with the `@zdl` of its own.

## The block

<a id="ps-r2"></a>
### PS-R2 (approved by the owner, 2026-12-30). `project.md` starts with what the project uses

It is the front matter of `docs/project.md`, under `spec`. Each entry is a place, `from`, and its files by kind: `useCases`, `eventModels`, `zdl`, `zfl`, `openapi`, `asyncapi`. A kind has one path or a list. An unknown key is an error at its line.

```yaml
---
spec:
  - from: ["../arcadia-editions-modulith-api", "https://raw.githubusercontent.com/arcadia-editions/arcadia-editions-modulith-api/main"]
    zfl: business-flows/place-order-flow.zfl
    eventModels: [eventmodeling/customer-order.md, eventmodeling/warehouse-shipment.md]
    zdl: [orders-checkout-domain-model.zdl, catalog-inventory-domain-model.zdl]
    openapi: orders-checkout-openapi.yml
---
```

Without `from`, the paths are of the repository itself. *Example:* Pista Aberta, a project of its own with everything inside, has `zdl: docs/models/*.zdl`, `zfl: docs/business-flows/*.zfl` and `eventModels: docs/eventmodeling/*.md`.

A path stays inside its place, with no `..`, and a `*` is any text of one name: `docs/use-cases/*-*.md` leaves the `README.md` out (*agent's detail*). What is wrong is a problem at its line, and the rest of the block still counts.

The table of `project.md` keeps what is not a file of the spec, such as the board and the test data. The rows that say the same as the block are removed.

*Decided by the owner on 2027-01-01 ([SYS/1.10](../work/backlog.md#trial-35)); the linter of zenwave-sdk has it since 2.14.0, not released yet:* `**` is any number of folders, none included, so that use cases can be nested: `docs/use-cases/**/*-*.md`. A `*` can already be the name of a folder: `docs/use-cases/*/*-*.md`. `**` is a whole name of the path, and does not go into hidden folders nor into `node_modules`, `target`, `build` or `dist` (*agent's detail*).

**Approved by the owner, 2027-01-01; the linter of zenwave-sdk has them since 2.14.0, not released yet.** Three keys more: `iterations` ([PS-R13](#ps-r13)), `glossary` and `adrs` ([PS-R16](#ps-r16)). `iterations` is a path, a list, or a group when something of an iteration has another name:

```yaml
spec:
  - iterations: docs/iterations/*/iteration.md
```

```yaml
spec:
  - iterations:
      files: docs/iterations/*/iteration.md
      contract: verification-contract.md   # default
      report: assurance-report.md          # default
      board: docs/tasks.md                 # default; or an address, such as Jira or GitHub Issues
```

- Without the key, `docs/iterations/*/iteration.md` is looked for, and it is no error that there are none.
- With it, the board has its place in the block, and its row leaves the table of `project.md`. The test data stays in the table.
- A group without `files` has the ones of the convention (*agent's detail*).
- An unknown key of the group is an error at its line, as in an entry (*agent's detail*).
- **Test for any new key:** it is part of the spec, a tool already reads it, and another project may have it somewhere else. So there is none for tours, scope, questions or backlog.

<a id="ps-r12"></a>
### PS-R12 (approved by the owner, 2027-01-01). The block says where things are, and nothing about process

| Level | What it is |
| --- | --- |
| The `spec` block | where things are |
| The skills of zenwave-sdd | AI assistants for the loop with a person: grilling, test data, executable contract. Useful with any AFK loop, or with none |
| Required by no tool | having iterations, the `Actor:` line, numbers in the file names, a given folder |

Without what is not required less is shown, and it is never an error.

*Example, for the documentation and without code, detection or key of its own; not tried on a real project:* a project that uses OpenSpec. Its archived changes stay out, because they are one level deeper.

```yaml
spec:
  - useCases: openspec/specs/**/spec.md
    iterations:
      files: openspec/changes/*/proposal.md
```

<a id="ps-r11"></a>
### PS-R11 (approved by the owner, 2027-01-01; not built). The name of the file is a setting

`docs/project.md` is the default. The name can be another one in the settings of the workspace. The skills and the agents do not read those settings, so a project that changes it says it in its `AGENTS.md`: it is the price of the flexibility. How it is set is open ([PS-Q7](#ps-q7)). Work: [SYS/1.11](../work/backlog.md#trial-35).

<a id="ps-r3"></a>
### PS-R3 (approved by the owner, 2026-12-30). The places of `from` are tried in order, for each file, and the first that has it wins

As the locations of `@zdl` are ([NAV-R9](../zenwave-lsp/navigation-spec.md#nav-r9)). A place is a folder, relative to the root of the repository, or an address. With the repository next door cloned, its files are used, with their uncommitted changes; without it, or on the web, the ones of the address. A file that no place has is an error on its line that names the places tried.

In the editor it is `spec.file-missing`, on the path as it is written; a mistake of the block is `spec.invalid`, and an event model of no known format ([PS-R6](#ps-r6)) `spec.format-unknown`. Of an address the error says that it cannot be read and why that may be, because the server is not told: it is not there, it is private and the editor has no credential for it, or its domain is not in `zenwave.architecture.allowedDomains`. Where the folders cannot be listed, as on the web, no file is said to be missing.

An entry with an address takes no `*`, because an address does not list a folder: it is an error, so that the spec is the same in both places.

<a id="ps-r4"></a>
### PS-R4 (approved by the owner, 2026-12-30; `main` confirmed on 2026-12-31). The address says the version: `main` for the current spec, a tag for one that stays

The usual one is `main`. An implementation that stays at an old version lists only addresses with its tags, and no folder: the repository next door has the current spec, which is not its own. *Example:* `orders-checkout-service-java` uses `https://raw.githubusercontent.com/arcadia-editions/orders-checkout-api/release/service-all/v0.2.0`.

<a id="ps-r10"></a>
### PS-R10 (approved by the owner, 2026-12-30). A private address of the block is read with the user's credentials, only on an origin they have authorised

It works as for the manifest ([0008](../decisions/0008-credentials-are-handed-over-per-request.md), [AR-R7](architecture-resources.md#ar-r7)). The address is read without a credential first. When it is refused, the server asks the editor, which answers only for the origins in `zenwave.credentials.origins`, a setting of the user that no repository can change. `project.md` authorises nothing. The domain has to be in `zenwave.architecture.allowedDomains` too, or the address is not read at all.

*Example:* with `raw.githubusercontent.com` in the allowed domains and a GitHub session in the editor, `from: https://raw.githubusercontent.com/acme/orders-private/main` is read. GitHub is in `zenwave.credentials.origins` by default; any other host is added by the user.

*Agent's details:*

- Only the addresses that a block names. A direct one of a `@zdl` that no block names is still read without a credential ([NAV-Q9](../zenwave-lsp/navigation-spec.md#nav-q9)).
- A 404 of a known Git host is a refusal, because it is how GitHub answers for what is private. With the credential, it means that the file is not there.
- A credential that is refused is not asked for a second time, unlike with the manifest: these files are read without anyone asking, and each could open a sign-in dialog.
- After signing in or recording a credential, a file that failed is read again when any file changes.

<a id="ps-r5"></a>
### PS-R5 (approved by the owner, 2026-12-30). With the block, only its files count, and the ZDLs that its flows name

An event model or a ZFL of the project is checked against the ZDLs of the block and those of the `@zdl` of its flows. Files of the open folders that are in neither are not offered, so the copies of a module in other repositories are never ambiguous ([EM-R6](event-modeling.md#em-r6)). The ZDLs that come only from a `@zdl` are of other systems. When a ZDL of the block and another have the same `id`, the one of the block wins.

The project of an event model is the nearest `docs/project.md` above it, in its repository, that has a block. When that repository is not open in the editor, an open project that lists the event model goes first (*agent's detail*). *Example:* with only `arcadia-editions-modulith-service-kotlin` open, `../orders-domain/eventmodeling/customer-order.md` is checked against the ZDLs of the service.

A flow of the project works the same way (*agent's detail*). Its systems take the ZDL of the block instead of another copy with the same `id` that their `@zdl` finds first: going to the definition of a command, the findings of the flow and its views. A click on the text of the `@zdl` still opens the file written there.

An open ZDL of the block gets the [destination conflicts](navigation-map.md#nav-r17) of the event models of the block, also of those in a repository that is not open.

When a ZDL of the block is not found, the map says so, with the line of the block, and the event model does not get `em.module-missing` for it ([EM-R8](event-modeling.md#em-r8)).

Without the block, the files are those of the open folders, as today.

<a id="ps-r6"></a>
### PS-R6 (partial: the editor does it, and a dossier only reads event models in Markdown). An event model may be in any format with a reader, and one file is the one that counts

The block does not say the format: the reader is chosen by the content ([EM-R2](event-modeling.md#em-r2)). Mermaid is the default, and Emlang stays only as a reference (owner, 2026-12-27). Copies in another format are not listed. A listed file that no reader recognises, such as evml or TEML, is an error on its line.

<a id="ps-r7"></a>
### PS-R7 (approved by the owner, 2026-12-30; the linter and the request of the editor do it). The tools say which files they used and from where

The editor has a list of the files of the project by kind, each with its place, and the linter names them in its report: at the end of the text, in `project` in JSON and in `artifacts` in SARIF (*agent's detail*). In the linter, `zdlFiles` and `zflFiles` go instead of those of the project for the event models, and a `project.md` without a block is a tool failure (*agent's detail*). What comes from an address is only to read. Nothing warns that the spec and the code are of different versions: the spec goes ahead of the code on purpose.

## Iterations

<a id="ps-r13"></a>
### PS-R13 (approved by the owner, 2027-01-01; built, not released). An iteration is a list of use cases, and each one brings its models

It is the unit of the AFK loop, ours or another, and it limits what there is to read: a smaller dossier, a shorter Spec Tour. It only points to the spec, so deleting one loses nothing of it.

- **The least:** a Markdown file with a title. Its links to files of `useCases` are its use cases. With a section `## Use cases` only the links of that section count; without it, all of them.
- Without any link it is listed, with no error and no dossier.
- The goal, what is left out, the outcomes and the number are optional.

**No deltas and no archive.** The spec is edited directly and git has the change; what is approved is the tag `baseline/<id>-<n>`. A delta of a ZDL, a ZFL or a Mermaid model could not be read by the linter or the diagrams until it was merged. A use case says what holds today; what changes belongs to the iteration, in its goal and its tasks.

<a id="ps-r14"></a>
### PS-R14 (approved by the owner, 2027-01-01; built, not released). The contract and the report are beside the iteration, and the board is a link

- `contract` and `report` are **file names in the folder of the iteration**, not paths. The contract is what validates the iteration; the report is what was demonstrated, and helps to decide the OK. One that is missing is not shown and is not an error, even when its name is in the block.
- When several iterations share a folder, such as `docs/releases/*.md`, neither is looked for, nor are its other files listed.
- The Spec Tours of an iteration are in the folder `tour` beside it, wherever it is.
- `iterations` works with `from`. `board` is **a path from the root of the repository of `project.md`**, also then, or an address. The documentation has to say that it is not as the other two. No tool of the editor reads it, so there are no credentials and no API. Without the file there is no button and no error. Archived boards are not shown.

The dossier takes the guarantees from the contract, whatever its name ([DOS-R41](dossier.md#dos-r41)).

<a id="ps-r15"></a>
### PS-R15 (approved by the owner, 2027-01-01; built, not released). The state of an iteration is facts, never phases

No phase is computed, and there is no `status:` written by hand.

| What there is | What is shown |
| --- | --- |
| contract with a date in `approved:` | approved, with the date |
| contract with `approved:` empty | not approved |
| contract without that line | only the link |
| report with its result and `released:` empty | the result, not decided |
| report with a date or `no` in `released:` | the result, and released on that date, or not released |
| neither | nothing |

*Agent's details:* `approved:` and `released:` are lines of the text, not front matter, and the result is the line `**Result:**` of the report, as in the formats of zenwave-sdd. After `no` there may be a reason. A report without one of its two lines shows only the other. Any other text after `approved:` or `released:` counts as a missing line. With a contract and a report, both facts are shown.

*Example:* Approved 2026-03-10 · 1 of 2 guarantees demonstrated, not decided.

The number of open questions that stop it is one more fact ([PS-R18](#ps-r18)), and is shown while the iteration is not released: *Not approved · 1 open question*.

## The open questions

<a id="ps-r18"></a>
### PS-R18 (approved by the owner, 2027-01-02). A question says in `blocks:` what it stops, and which iterations that is gets computed

The open questions are in one folder, `docs/questions/Q-<nn>*.md`, none inside an iteration, and it is no key of the block ([PS-R2](#ps-r2)). A question has no iteration of its own: an iteration is a list of use cases ([PS-R13](#ps-r13)), so what a question stops follows from it.

| `blocks:` | What it stops |
| --- | --- |
| links to use cases | the approval of every iteration that has one of them |
| `T-08, T-09` | only those tasks and the ones that depend on them; the rest of the iteration goes on |
| `all` | the approval of any iteration |
| `nothing` | nobody: it is open in the project |

- It is required. Without it, or with a value that cannot be read, the gate fails and the page shows the question at the top, so what was forgotten never passes in silence. It is not an error of the page.
- Use cases and tasks can go together, and each one stops its own. `all` and `nothing` go alone.
- A use case of another repository is linked by its path in the working copy, as the models are.
- An agent that does not know which use cases are affected writes `all`.
- **An agent can widen `blocks:`, and only a person narrows it.** That is how an iteration is approved with a question open on purpose: the person changes it to a task or to `nothing`, and the commit says who and when. There is no mark of exception. The gate lists the questions that do not stop the iteration, for the person to see what they leave open.
- In a model, a `TODO(question)` without `Q-<nn>` stops the gate of an iteration that has that model; with it, the `blocks:` of the question rules. The page does not show them.

*Example:* Q-09 blocks *Book a slot*. An iteration created tomorrow with that use case is stopped by it, and nobody has to edit the question.

*Agent's details:* `blocks:` is a line of the text before the first section, not front matter. A link that leads to no use case of the project makes the value wrong. The old line `iteration:` is ignored.

<a id="ps-r19"></a>
### PS-R19 (approved by the owner, 2027-01-02). When an iteration ends, a question about it is decided or its `blocks:` changes

1. What counts are the questions that block a task of its board or one of its use cases, or `all`. Those of `nothing` do not.
2. To end without deciding one, the person changes `blocks:` from the task to the use case, or to `nothing`. It then stops the next iteration with that use case.
3. A board is not archived while a question names one of its tasks: the id would point to nothing, and the next board can have the same one. The orchestrator says so and proposes the change.

A question of `nothing` still has to be decided. "Not for now" is already a decision, and goes to `docs/scope.md`; work that no model asks for goes to `docs/backlog.md`. They are looked at again when `zenwave-grill-models` starts on an iteration and at the gate, with no dates.

## The glossary and the ADRs

<a id="ps-r16"></a>
### PS-R16 (approved by the owner, 2027-01-01; built, not released). `glossary` and `adrs` are of the spec, and have a default

The defaults are `GLOSSARY.md` and `docs/adr/*.md`. With the key, only what it says counts. It works with `from`, so both can be in the repository of the models. A default file that does not exist is not an error; one written in the block is ([PS-R3](#ps-r3)).

The dossier takes them from the block too ([DOS-R41](dossier.md#dos-r41)).

## The skills

<a id="ps-r17"></a>
### PS-R17 (approved by the owner, 2027-01-01; built, not pushed). The skills take the paths from the block, and keep their format

They read `iterations`, `glossary` and `adrs`. Without a key they use the defaults, which are the paths of today.

- The `<id>` of an iteration is the name of its folder, or the file name without `.md` when it shares the folder. The branch `afk/<id>` and the tag `baseline/<id>-<n>` come from it.
- When iterations share a folder, a skill does not write a contract: it says so, and proposes a folder for each.
- With an address in `board`, `zenwave-tasks-*` and the orchestrator say at the start that they need a file. The skills of the loop with a person work the same.

## The welcome page

<a id="ps-r9"></a>
### PS-R9 (approved by the owner, 2026-12-30). Opening a repository with a `spec` block opens a page that shows how to find one's way in the project

Idea of the owner. The first thing someone sees is where everything is, without knowing the folders or the ZenWave commands.

- It is a tab, *Welcome to `<project>`*, each time a workspace folder with a `spec` block in its `docs/project.md` is opened. Without the block nothing opens.
- At the top, the title and the first paragraph of `project.md`, and its buttons: *Navigation Map*, *Spec Tour* ([WALK-R16](spec-walkthrough.md#walk-r16)) and *Spec Dossier*. Then how many files of each kind there are; a click goes to their section.
- Below, one section for each kind of the block, in the order in which they are read: use cases, event models, flows, models and APIs. Each says in one sentence what it is for and the folder of its files, and lists them by their title, with the place of those from another repository ([PS-R7](#ps-r7)). A click opens the file, and its small icons open its views, such as the map of an event model, the diagrams of a ZDL or the state graph of a flow. A use case has its tour, or the button to create it, and no dossier, which is of a project or an iteration ([DOS-R30](dossier.md#dos-r30)) (owner, 2027-01-01).
- **Everything opens to the right** of the page, which stays in view (owner, 2027-01-01).
- In the title bar of `project.md` there is only the button that opens this page, with the icon of ZenWave (owner, 2027-01-01).
- A file that no place has is in its section, with the places that were tried. A kind that the block does not have is left out.

**Approved by the owner, 2027-01-01:**

- **Use cases.** Subfolders, if any, are groups that fold, so the author chooses the criterion. Each row shows its `Actor:` as it is written, and a box filters by title and actor: in Pista Aberta "staff" finds 6, also the 3 where it is the second actor. `Actor:` is free text that no tool splits, so a flat project has no groups by actor.
- **Iterations,** a section of their own, the first one (*agent's detail: its place was not discussed*). Each row has its state ([PS-R15](#ps-r15)) and, in a fixed and prominent place, its contract and its report, which open in the Markdown preview. Its Spec Tour and its dossier open from there too ([DOS-R39](dossier.md#dos-r39)). The other Markdown files of its folder, such as `evc.md`, are listed below by title, without repeating the ones that belong to a key of the block.
- **Order of the iterations:** by name, the last one first, with numbers compared as numbers. Folders group them as the use cases. Those with a date in `released:` go to a folded group at the end; `released: no`, or no report, stays above. No file is moved.
- **Board:** one button in the header of the iterations. A file opens in the Markdown preview, an address in the browser. With two entries that name different boards, one button for each (*agent's detail*).
- **Glossary and ADRs** are the last sections, before the folded questions.

**Open questions** ([PS-R18](#ps-r18)), approved by the owner, 2027-01-02:

```
 ⚠ 2 questions stop something
   Q-09 Usage rules nobody sees        Book a slot → 02-book-and-cancel
   Q-12 Who pays the refund fee        T-08

 Iterations
   02-book-and-cancel    Not approved · 1 open question     [contract]
 Use cases
   Book a slot           Actor: citizen · 1 open question
 ▸ Other open questions (5)
```

- **At the top, what stops something:** those of `all`, of a task, or of a use case in an iteration that is not released, and those whose `blocks:` is missing or wrong. With none, there is no section.
- **A mark with their number** on the iteration and on the use case leads to their questions. A released iteration has none.
- **Folded, at the end, the others:** those of `nothing`, and those of a use case that is in no iteration, or only in released ones.
- **Two actions, and no more.** A click on the title opens it in the Markdown preview. *Copy prompt* copies `/zenwave-grill-models resolve docs/questions/Q-09-usage-rules-nobody-sees.md`, because to decide needs an agent that takes the answer to the spec. There is no button to choose an option: it would look decided without a change in the spec.
- A question of a task does not mark its iteration, because no tool of the editor reads the board ([PS-R14](#ps-r14)). Those that the AFK loop writes are in its branch, so the page does not have them until the merge: the orchestrator tells the person.

Details: a check *Show when this repository opens* turns it off for that repository, and the command *Open Project Welcome* opens it at any time; with files already open, the tab is behind them; a file at an address opens in the browser; what is wrong in the block is at the end, with its line; it is the list of SYS/1.5, not one more. With two repositories in the workspace, each has its page and only the first opens.

## Which code corresponds to which spec

<a id="ps-r8"></a>
### PS-R8 (proposed). The README of an implementation has a table of its tags and the tags of the specs it was built from

One row for each version of the code: its tag, and those of its models and contracts, of the APIs it consumes, of its flow and of its event models. When the code is adapted to a newer spec, both are tagged and a row is added. It is a convention: no tool reads it.

*Example:* `arcadia-editions-modulith-service-kotlin` at `website-docs/2026-12` was built from `arcadia-editions-modulith-api` at `release/service-all/v0.10.3` and the flow at `baseline/place-order-flow-5`, with no event models.

## Open questions

- **PS-Q1.** Are the use cases and event models types of artifact in the global manifest, and published in `service-all` as the ZDLs are? The model of the manifest takes any type; its schema was not checked.
- **PS-Q2.** Are the contracts of the services that a project consumes listed in the block, or do they come from the `apis` of its ZDL?
- **PS-Q3.** Can the files of a folder next door be edited from here? Nothing forbids it today, and they are other repositories, with their own commits.
- <a id="ps-q4"></a>**PS-Q4.** How does the server get a private address? **Decided by the owner, 2026-12-30:** with the credentials of the user, only for the origins that they have already authorised. It is [PS-R10](#ps-r10).
- <a id="ps-q5"></a>**PS-Q5.** Can `iterations` have `from`, when the iterations are in another repository? **Decided by the owner, 2027-01-01:** yes, and `board` is always of the repository of `project.md` ([PS-R14](#ps-r14)).
- <a id="ps-q6"></a>**PS-Q6.** How does one know what is already built, when the spec goes ahead of the code? Today only the table of [PS-R8](#ps-r8) says it, and no tool reads it.
- <a id="ps-q7"></a>**PS-Q7.** How is the name of `project.md` configured ([PS-R11](#ps-r11))?
- <a id="ps-q8"></a>**PS-Q8.** Without the key `iterations`, does the editor look in `docs/iterations/*/iteration.md`, as the skills do? **Decided by the owner, 2027-01-01:** yes, and without an error when there are none, as the glossary ([PS-R16](#ps-r16)).
