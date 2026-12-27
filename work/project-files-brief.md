# Brief: which models does this project use?

Written 2026-12-27 for a session that did not see the conversation behind it. It is to explore and design with the owner, not to implement. Task: [SYS/1](backlog.md#system-files).

**Answered 2026-12-27:** the rules are in [the spec of a project](../flows/project-spec.md), and what is left of the questions at its end. Three things of this brief were not so: the event models of Arcadia are not in `arcadia-editions` but in `arcadia-monolith`; the `@zdl` of the flow were those of the modulith, also for the microservices; and in Arcadia the flow is no longer in the repository of the architecture.

## The question

The owner opens the repository of an implementation, such as `arcadia-editions-modulith-service-java`, whose models are in other repositories. From there the editor, the linter and the agents should reach its whole spec: event models, ZDLs, ZFLs and API contracts. How do they know which ones?

It must also be right for a project that has everything inside, such as Pista Aberta, without asking it for anything new.

## What the owner has said

- `zenwave-architecture.yml` is **global**. It is not of one implementation, so it does not say which one is open.
- `zenwave-scripts.zw` is not enough: it has neither the ZFLs nor the event models.
- What comes closest is the project overlay, `docs/zenwave-sdd-overlay.md`, "but it is almost a new manifest".
- Another manifest is better not invented, though it is not ruled out.

## What exists, looked at on 2026-12-27

Paths are from `C:/Users/ivangsa/workspace`.

| Where | What it says | What it lacks |
|---|---|---|
| `arcadia-editions/arcadia-editions-architecture/zenwave-architecture.yml` | domains, services, repository, version and artifacts (zdl, zfl, openapi, asyncapi), and how to find them: the repository next door, or git | which are of this implementation: the 6 modules are there twice with the same `id`, microservices and modulith. It lists no event models |
| `zenwave-scripts.zw`, in the 8 services | the package of models, `@import("…:service-all:0.10.3")`, and each `zdlFile "classpath:/…"` | ZFLs, event models, and the ZDLs of the other systems |
| `docs/zenwave-sdd-overlay.md`, in the 8 services and in Pista Aberta | a table, *Where things are*: flows, ZDLs, contracts, event models in Pista Aberta, tests, board, commands | it is for people and agents: notes among the paths. No tool reads it |
| `@zdl(…)` in the `systems` of a ZFL | which ZDL each system is, with a local path and a URL | only what that flow uses |
| `zenwave.workspace.manifest`, a VS Code setting | where the global manifest is | the project |

**What the tools do today.** For an event model, the language server lists the files in the folders open in the editor, or on the web the ones the client sends, and picks each ZDL by the end of its `id` ([EM-R6](../flows/event-modeling.md#em-r6)). The linter takes `zdlFiles=` and `zflFiles=`. A map is the event models of one folder ([NAV-R1](../flows/navigation-map.md#nav-r1)). None of them reads the global manifest.

**What goes wrong in Arcadia.** With only the service open there are no models. With the folder of all the repositories open there are 18 ZDLs for 6 modules, three of each with the same `id` (microservice, modulith and an experiment). The nearest path wins or it is ambiguous, and nobody sees which one was used.

Code to start from: `zenwave-lsp/lsp-core/src/commonMain/kotlin/io/zenwave360/lsp/core/eventmodel/EventModels.kt` (how files are listed), `dsl-kotlin/dsl-eventmodeling/…/lint/OfferedFiles.kt` (how one is chosen), `zenwave-architecture/architecture-manifest` (the global manifest), `zenwave-sdd/templates/project-overlay.md` and `zenwave-sdd/install.sh`. Use the branch `feature/navigation-map` of dsl-kotlin, zenwave-lsp, zenwave-sdk and VS Code: event modeling is not in all the published branches yet.

## The proposal so far, not decided

Two files that answer two questions. The global one says **what exists**. The one of the project says **what is used here**, only with paths, at the top of the overlay:

```yaml
---
models:
  zdl: ../arcadia-editions-modulith-api/*-domain-model.zdl
  zfl: ../arcadia-editions-architecture/business-flows/place-order-flow.zfl
  eventModels: docs/eventmodeling/*.md
---
```

- The ZDLs of the other systems come from the `@zdl` of the flows, only to read.
- When a repository is not cloned, the global manifest says where to read it, by repository and path.
- Without this block, the open folders, as today.
- The editor and the linter show what they used and from where.

## Alternatives to weigh

1. **The top of the overlay.** The file is already there. Against: the tools would read a file named after the skills.
2. **A file of its own**, such as `zenwave-project.yml`, to which the overlay points. Cleaner for someone without the skills. Against: one more file. A `.zenwave/config.yml` existed and was dropped ([D18](owner-decisions-2026-11-12.md)): find out why first.
3. **A reference to the global manifest and the ids of the services**, `uses: [modulith.application.arcadia-editions-modulith]`, with no paths. Nothing is repeated and it gives versions and remote files. Against: it needs a global manifest, and that one would have to say which flows and event models go with a service.
4. **To extend `zenwave-scripts.zw`** with the ZFLs and the event models. One file less. Against: it is for generating code, a new project does not have it until the end, and it would be a change of the ZW language.
5. **To deduce it** from the scripts and the global manifest, with no new text. Against: no event models, and which flows are of the project is a guess.

## Questions for the owner

1. Which of the five, or which mixture?
2. Where do the event models of Arcadia live: with the implementation, with the ZDLs (`…-api`) or in the repository of the architecture? They are the same for the modulith and the microservices, or are they?
3. Are they published with the ZDLs in `service-all`, and are they a type of artifact in the global manifest?
4. Which contracts are included: the OpenAPI and AsyncAPI of the project, and those of the services that it consumes?
5. When the ZDL next door is newer than the one that the code was generated from (the modulith imports 0.10.3, the global manifest says 0.11.0), which one is shown, and is there a warning?
6. Can one edit the models of another repository from here, or only read them? The ones of other systems?
7. Has it to work on the web, where there are no neighbouring folders?

## What should come out

- A decision for each question, with a short example for each of three cases: the Arcadia modulith, one Arcadia microservice, and Pista Aberta.
- The rules, in the right document of this repository, marked *proposed*, and SYS/1 divided into tasks for each repository.
- What becomes of the table of the overlay and of the skills that read it.

## Limits

- No change of the ZDL, ZFL or ZW languages without the owner's explicit yes. Simplifying `systems` is another task ([SYS/2](backlog.md#system-files)) and does not wait for this one.
- Do not edit Arcadia nor Pista Aberta: only read. There are uncommitted changes of others.
- No push, no publishing. Another session is working in zenwave-platform-vscode, zenwave-architectural-vistas and this backlog: look at `git status` before editing.
