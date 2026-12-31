# SYS/1 for the orchestrator: where it stands

State on 2026-12-31. Rules: [the spec of a project](../flows/project-spec.md). Tasks: [SYS/1 and SYS/3](backlog.md#system-files).

**What it is.** Open the repository of one implementation, and the editor, the linter and the agents reach its whole spec: use
cases, event models, ZDL, ZFL and API contracts, also those of other repositories. A `spec` block at the top of
`docs/project.md` lists them. Each file is taken from the first place that has it: a folder next door or an address.

**What is left before anyone can use it:** publishing. The tools and the template are done, but only locally.

## Done

| Task | What | Where |
| --- | --- | --- |
| SYS/1.1, 1.2 | reads the block; its ZDLs go before other copies with the same `id` | dsl-kotlin, published in 1.14.0 |
| SYS/1.3, 1.9 | the server finds the files; the welcome page | zenwave-lsp and VS Code, local |
| SYS/1.4 | `jbang zw -p Lint projectFile=docs/project.md`: one run, one report, with the files used | zenwave-sdk, `feature/lint-project`, `50aec17a` and `a99f4485` |
| SYS/1.6 | the block in the template; `lint-zdl.sh` without files checks those of the block; skills, installer and manual; the table of tags for the README of an implementation | zenwave-sdd, `main`, `3cfa163` |
| SYS/3, first part | `docs/project.md` replaces the overlay | zenwave-sdd, `main`, `22aa7dd` |

Arcadia was also reorganised by domain, and pushed to `main` on 2026-12-27: the flows, use cases and event models are in
`orders-domain`, `catalog-domain` and `fulfillment-domain`, and the modulith keeps its own copy in `arcadia-editions-modulith-api`.

**Checked.** zenwave-sdk: the 677 tests of `zenwave-sdk-cli` passed on `50aec17a`; after `a99f4485`, only the 53 of the lint, all
passing. The other modules of the SDK were not run. `lint-zdl.sh` was tried with the local 2.13.0-SNAPSHOT on Pista Aberta (0 errors, 1
warning), on the ZDLs and the flow of the modulith (0 errors, 6 warnings), on a missing file, on a ZDL warning with and without
`--strict`, and on a clean installation. Nobody has reviewed either change, and no skill was run with an agent.

## Decisions of the owner

- An event model, a use case or a ZFL belongs to the domain that runs its first command.
- Only `arcadia-editions-modulith-service-kotlin` moves to the new specs. The other seven stay at `website-docs/2026-12`.
- Kotlin adopts the **experimental** flow, with the ZDLs of `feature/command-outcomes` of `arcadia-editions-modulith-api`.
- The addresses of the block are at `main`, not at a tag, so SYS/1.8 is not done.
- The event models are in Mermaid. Emlang is only a reference.
- The use cases and event models of Arcadia are good for now; the owner will review them. EventCatalog waits.
- No change of ZDL, ZFL or ZW without the explicit yes of the owner.

## What is not pushed

| Repository | Branch | Commits on no remote |
| --- | --- | --- |
| zenwave-sdk | `feature/lint-project`, from `develop` | 3: these two, and `e3da2902`, of the owner |
| zenwave-sdd | `main` | 9 |
| zenwave-specs | `main` | 109, and the one of this file |
| zenwave-lsp | `feature/spec-tour` | 13 |
| zenwave-platform-vscode | `feature/navigation-map` | 50 |
| arcadia-editions-modulith-api | `feature/command-outcomes` | 8 |

The owner has not approved pushing any of these. zenwave-lsp and VS Code also have the work of the Spec Tour and the map.

**Uncommitted, and of the owner: do not touch.** In Arcadia: four ZDLs in modulith-api, two flows in architecture, and one file in each
of `orders-domain` and the Kotlin service; there were also changes in `payments-processing-api` and the Quarkus service on 2026-12-27. In
Pista Aberta, 124 paths.

## What comes next

1. **Review** `feature/lint-project` of zenwave-sdk and `3cfa163` of zenwave-sdd.
2. **Release zenwave-sdk 2.12.1, and then push zenwave-sdd.** In that order: `lint-zdl.sh` without files needs 2.12.1. With an older
   SDK it fails and says so, because the SDK itself ignores `projectFile` and answers that all is well.
3. **SYS/1.7 and the rest of SYS/3.** Kotlin: rename `docs/zenwave-sdd-overlay.md` to `docs/project.md`, add the block, update its
   skills. Pista Aberta has the file and the block; its table still repeats the rows of the block, and its lint command names folders.
4. **The experimental flow of Arcadia.** The owner commits their four ZDLs, `feature/command-outcomes` goes to `main`, and it is
   tagged. Then the Kotlin code is adapted, with its row of tags in the README ([PS-R8](../flows/project-spec.md#ps-r8)).
5. **The site.** `lint.md`, the lint guide that the skills carry, does not name `projectFile`. It is edited in the site repository
   and fetched with `scripts/update-references.sh`.

## Waiting for the owner

- The yes to push and to release, points 2 and 4.
- PS-R1 and PS-R8 are still *proposed* in the rules, although they are already applied.
- SYS/1.5, the list of files in VS Code: the welcome page may already cover it. Recommended: close it.
