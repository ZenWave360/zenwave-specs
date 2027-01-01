# The spec of a project

<a id="project-spec"></a>

**Status:** rules approved by the owner on 2026-12-30, from their answers of 2026-12-27. The file is `docs/project.md` since 2026-12-29; it was `docs/zenwave-sdd-overlay.md`, and that name is not kept anywhere. Built in the editor: the block is read and its mistakes are marked in the file ([PS-R3](#ps-r3)), and [dossiers](dossier.md#dos-r30), [navigation maps](navigation-map.md#nav-r22), event models, ZDLs and flows use its files ([PS-R5](#ps-r5)). Private repositories are read with the credentials of the user ([PS-R10](#ps-r10)). The linter of zenwave-sdk does it too, with `projectFile`, from 2.12.1, and the template, the skills and `lint-zdl.sh` of zenwave-sdd use the block. Work: [SYS/1](../work/backlog.md#system-files).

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

*Decided by the owner on 2027-01-01 ([SYS/1.10](../work/backlog.md#trial-35)); the linter of zenwave-sdk does not know it yet:* `**` is any number of folders, none included, so that use cases can be nested: `docs/use-cases/**/*-*.md`. A `*` can already be the name of a folder: `docs/use-cases/*/*-*.md`. `**` is a whole name of the path, and does not go into hidden folders nor into `node_modules`, `target`, `build` or `dist` (*agent's detail*).

<a id="ps-r11"></a>
### PS-R11 (approved by the owner, 2027-01-01; not built). The name of the file is a setting

`docs/project.md` is the default. The name can be another one in the settings of the workspace. The skills and the agents do not read those settings, so a project that changes it says it in its `AGENTS.md`: it is the price of the flexibility. Work: [SYS/1.11](../work/backlog.md#trial-35).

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
