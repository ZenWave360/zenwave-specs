# Diagrams of a command and of an event

Status: *proposed*, from the owner's idea of 2026-12-29. Work: [NAV/17 to NAV/21](../work/backlog.md#nav-model-lanes). Both are drawn by `dsl-views` from the ZDL alone, with no change of the language, and are the same in ZDL Diagrams, ZDL Docs and the navigation map ([NAV-R20](../flows/navigation-map.md#nav-r20)).

<a id="zd-r1"></a>
### ZD-R1 (proposed). The diagram of a command says all that it takes, calls, returns and publishes

A Mermaid `classDiagram`, left to right, with the service in the centre:

- `<<input>>`: the input with its fields and types. An `id` parameter is in the signature.
- `<<service>>`: its service, only with this command and its signature.
- One class for each service of its `@calls`, with the module as stereotype, or `<<service>>` when it is of the same ZDL, and the commands called. The arrow is dotted and says `1. calls`, `2. calls`, in the order in which they are written. Two calls to one service are one class, and its arrow has both numbers.
- `<<output>>`: what it returns with its fields, `: returns`.
- `<<errors>>`: the names of its errors in one class, `: or fails with`.
- `<<event>>`: one class for each event of `withEvents`, with its fields, `: publishes`.

What the command does not have is not drawn. The signature of a called command comes from its ZDL when it was read; otherwise only the name. Two classes with the same name, such as an entity that is input and output, have different ids and the same label.

*Example:* `bookSlot` of Pista Aberta: `BookSlotInput`, `MyBookingsService`, three services that it calls, `Booking`, three errors and `BookingConfirmed`.

<a id="zd-r2"></a>
### ZD-R2 (proposed). Each event has a diagram of its own

In ZDL Diagrams and in ZDL Docs an event is one `classDiagram`, with its fields and the types that it uses, under a heading with its name. There is no diagram with all the events together: with many of them the text cannot be read (owner, 2026-12-29).
