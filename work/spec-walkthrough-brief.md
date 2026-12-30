# Brief: slides that walk a person through a spec

Written 2026-12-30 for a session that did not see the conversation behind it. It is to explore and design with the owner, by grilling, not to implement. Nothing here is decided unless it says so.

**Answered 2026-12-30:** the rules are in [spec walkthrough](../flows/spec-walkthrough.md), with what is still open at its end. The tasks are in the [backlog](backlog.md#walk-tasks). The use case has not been tried by hand yet.

## The question

A person has to review and validate a whole spec that someone else, or an agent, wrote. The owner is doing it now for the first time, with Pista Aberta and Arcadia Editions, and took part in the interviews of both. There is an explorer of files (the welcome page), one of screens (the navigation map) and a document (the dossier). None of them tells a story: where to begin, what matters and what can be left for later.

## What the owner has said

- Animated slides so that a person understands the spec: use case by use case, and for each one its event model, choosing elements and zooming in and out of them.
- It need not be deterministic. An agent, with a skill and some judgement of what matters in the domain, builds the slides and guides the person.
- On pause, one can go to the code, the documentation or anything else, at any moment.
- The slides may have speaker notes, with text-to-speech, so that they even talk.

## A proposal to discuss (agent's)

Two parts, so that the judgement is the agent's and the drawing is ours:

1. **A script**, a file that an agent writes with a skill: a list of steps, each with its use case, the element of the map to go to, what to highlight, and the notes. It names only elements that exist, so a linter can say which steps are out of date when the spec changes.
2. **A player**, deterministic: it reads the script and moves the camera over the real navigation map, not over pictures. Paused, it is the map as always, with its links to the sources.

Before designing either: write by hand the script of one use case, *Book a slot* of Pista Aberta, and see whether it helps the owner review it.

## What exists

| What | Where | What it gives |
|---|---|---|
| Navigation map | [spec](../flows/navigation-map.md); page in `zenwave-architectural-vistas/packages/navigation-page` | screens, commands, read models and events with stable ids; a camera that flies to an element; `goTo` from the host; `openSource` to the line of a file |
| Graph of the map | `dsl-eventmodeling` in dsl-kotlin, `zenwave/navigationMap` in zenwave-lsp | the same as JSON: a script can be checked against it |
| Files of a project | [`spec` block](../flows/project-spec.md), `zenwave/projectFiles` | use cases, event models, flows, models and APIs, with their titles |
| Dossier | [spec](../flows/dossier.md) | one document with everything, by use case, that exports to HTML and compares with a version |
| Welcome page | [PS-R9](../flows/project-spec.md#ps-r9) | a place for a button that starts the walk |
| Skills | `zenwave-sdd` | where the skill that writes the script would go |

## Questions for the owner

1. **To validate or to explain?** Understanding is not validating: a story told well makes one nod. To review, each use case may have to end in something to decide: which rules the owner approved, which ones an agent supposed, what is left out. Is the answer (agree, no, doubt) kept, and where?
2. **Who watches it?** The owner, someone of the business, a new developer. One script for all, or one for each?
3. **Where?** Only in VS Code, or also as one HTML file to send, as the dossier?
4. **Who keeps the script?** Is it a file of the repository that is reviewed and kept, or is it made again each time?
5. **How long?** A walk of the whole project, one of each use case, or only of what changed since a version?
6. **What is shown besides the map?** The text of the use case, the class diagram of a command, the states of an aggregate, the flow of the system.
7. **Where does the agent get what matters?** From marks in the documents, such as decisions and open questions, or from its own judgement; and how is a wrong judgement noticed?

## Not checked

- Whether the speech of the browser (`speechSynthesis`) works inside a webview of VS Code, and with which voices in Spanish.
- Whether the ids of the map stay the same when a screen or a command is renamed. A script would break there, and the linter has to say it.

## What should come out

- The answers, and the rules in a new document of `flows/`, marked *proposed*.
- The script of one use case written by hand, with what the owner thought of it.
- Tasks for each repository in the [backlog](backlog.md).

## Limits

- No changes to ZDL, ZFL or ZW without the express approval of the owner.
- No copies of the content of Pista Aberta in other repositories.
- Nothing is published or pushed without the owner's yes.
