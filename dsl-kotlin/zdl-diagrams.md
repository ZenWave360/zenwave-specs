# Diagrams of a command and of an event

Status: *proposed*, from the owner's idea of 2026-12-29. Work: [NAV/17 to NAV/21](../work/backlog.md#nav-model-lanes). Both are drawn by `dsl-views` from the ZDL alone, with no change of the language, and are the same in ZDL Diagrams, ZDL Docs and the navigation map ([NAV-R20](../flows/navigation-map.md#nav-r20)).

<a id="zd-r1"></a>
### ZD-R1 (proposed). The diagram of a command says all that it takes, calls, returns and publishes

A Mermaid `classDiagram`, left to right, with the service in the centre. A query, and so a read model, has the same diagram (owner, 2026-12-29):

- `<<input>>`: the input with its fields and types. An `id` parameter is in the signature.
- `<<service>>`: its service, only with this command and its signature. Above the signature go the annotations of the command, one per line, as they are written (owner, 2026-12-29). `@calls` is not repeated there, because it is the arrows. An annotation longer than 80 characters is cut with `…`.
- One class for each service of its `@calls`, with its module as stereotype and the commands called. The module is the last part of the `id` of `config`; without the ZDL, it comes from the name of the client: `CatalogInventoryZdl` is `catalog-inventory`. The arrow is dotted and says `1. calls`, `2. calls`, in the order in which they are written, which is the one of execution. Two calls to one service are one class, and its arrow has both numbers: `3, 4. calls`.
- `<<output>>`: what it returns with its fields, `: returns`.
- `<<errors>>`: the names of its errors in one class, `: or fails with`.
- `<<event>>`: one class for each event of `withEvents`, with its fields, `: publishes`.
- The enums, entities and nested types of those fields, with their stereotype: `<<enumeration>>`, `<<entity>>`, `<<aggregate>>`, `<<embedded>>`. The arrow has the name of the field, and `"*"` for a list. The root of another aggregate is drawn, but its own fields are not followed. A type used by the input and also by the output or an event is drawn on both sides, so that no line crosses the service.

The arrows are written in the order of execution: the calls, then the return and the errors, then the events (owner, 2026-12-29). Mermaid places the classes from top to bottom in that order as long as no arrows cross, so the arrows to a type used by several classes are written last. In the 97 commands and queries of Pista Aberta all are in order (2026-12-29).

What the command does not have is not drawn. The signature of a called command comes from its ZDL when it was read; otherwise only the name. Two classes with the same name, such as an entity that is input and output, have different ids and the same label.

*Example:* `bookSlot` of Pista Aberta: `BookSlotInput`, `MyBookingsService`, three services that it calls, `Booking`, three errors and `BookingConfirmed`.

<a id="zd-r2"></a>
### ZD-R2 (proposed). Each event has a diagram of its own

In ZDL Diagrams and in ZDL Docs an event is one `classDiagram`, with its fields and the types that it uses. There is no diagram with all the events together: with many of them the text cannot be read (owner, 2026-12-29).

<a id="zd-r3"></a>
### ZD-R3 (proposed). ZDL Docs is a page of folded blocks

From the owner, 2026-12-29. The page has these sections, each one only when it has something:

| Section | One block for each |
| --- | --- |
| *Aggregates* | aggregate, with its diagram, its lifecycle and its rules; and one for the unused entities and enums |
| *Rules* | rule that is global, or whose aggregate is not in the page |
| *Services* | service: its description, its EventStorming diagram and its commands |
| *Domain events* | event ([ZD-R2](#zd-r2)) |
| *Glossary* | term, under the title of its kind |

The rules of an aggregate go inside its block, after the class diagram and the lifecycle, with a folded block for each rule (owner, 2026-12-29).

Inside a service, *Commands* is the table of its commands and then a block for each one with its diagram ([ZD-R1](#zd-r1)). There is no other section for commands, nor one for inputs and outputs (owner, 2026-12-29): they are in the diagram of their command, and their fields in the glossary. What a command answers when it fails is only a name in its diagram, so its fields are only in the glossary. *Contents*, *APIs*, and what a module of an architecture has besides (*Architecture*, *Consumes*, *Calls* and the like) are not folded.

Each block is a closed `<details id="…">` with its name as `<summary>`. The id is its anchor: the one its name would have as a heading, with `-1`, `-2` when a heading or another block of the page already has it. The contents list the sections, the aggregates, the global rules and the services.
