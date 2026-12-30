# Event Modeling

<a id="event-modeling"></a>

**Status:** rules *proposed*, from the owner's brief and answers of 2026-12-25. Work: [EM/1 to EM/6](../work/backlog.md).

## What it is

An event model describes the processes a **person** drives: they see something, decide, act and see the result. [ZFL](../dsl-kotlin/zfl-language.md) keeps the processes the **system** drives. One step of an event model may stand for several automatic steps that a ZFL has in detail: the person sees one thing happen ([EM-R13](#em-r13)). ZenWave reads an event model and checks it against the ZDLs and the ZFLs, in the editor and from a terminal.

The model is written in someone else's format. The main one is [the event modeling diagram of Mermaid](https://mermaid.js.org/syntax/eventmodeling.html), in a file of its own or inside Markdown (owner, 2026-12-25). [Emlang 1.2](https://emlang-project.github.io/spec-1.2.html) (YAML), the first we read, stays as the second until the owner drops it. We do not commit to any: each format is a reader of one intermediate model, and the checks know only that model ([decision 0028](../decisions/0028-event-modeling-formats-are-readers.md)).

## Who owns what

| Repository | Owns |
| --- | --- |
| dsl-kotlin, module `dsl-eventmodeling` | the intermediate model, the readers, recognising the format, choosing the ZDL of each module, the checks, the findings with their place |
| dsl-kotlin, module `dsl-kotlin` | looking up a service, a method, its input and its events in a ZDL, for these checks and for those of ZFL |
| zenwave-sdk | reading the files, the `Lint` report and the exit code |
| zenwave-lsp | supplying the open and workspace files, publishing the findings |
| VS Code | sending the files to the server |
| zenwave-sdd | running it with the other models in `lint-zdl.sh` |

zenwave-sdk and zenwave-lsp are thin: they supply text and translate findings to their own shape. A check, a rule id, a severity or a message written there is a mistake.

## The intermediate model

It holds the concepts of Event Modeling, not those of a format. Sources, read 2026-12-25: [the original article](https://eventmodeling.org/posts/what-is-event-modeling/) and its [cheat sheet](https://eventmodeling.org/posts/event-modeling-cheatsheet/); compared with [Emlang](https://emlang-project.github.io/spec-1.2.html), [Mermaid](https://mermaid.js.org/syntax/eventmodeling.html), [TEML](https://teml.org/docs/example/specification/), [the JSON schema of event-modeling-spec](https://github.com/dilgerma/event-modeling-spec) and [eventmodeling-hcl](https://github.com/event-modeling-hcl/eventmodeling-hcl) (its language spec was not read).

<a id="em-r1"></a>
### EM-R1 (proposed). Four blocks, the flows that join them, slices and timelines

**Blocks**

| Block | What it is | It has |
| --- | --- | --- |
| trigger | what asks for a command | one of: a **person** (actor and screen), an **automation** (a process of ours), an **external** system |
| command | the intention to change something | |
| event | a fact that happened | whether it comes from outside, when the format says so |
| view | the information that someone, or an automation, reads | |

Every block has the name as it was written. Commands, events and views have also a **context**, the autonomous part of the system they belong to (a swimlane of events in the original), and any block may have **fields**: name, type, whether it is a list. Each of these is empty when the text does not say it, and a reader never makes one up.

**Flows.** A flow goes from one block to another: that is what makes it an event model and not a list. These are the ones that exist:

```mermaid
flowchart LR
    t[trigger] --> c[command] --> e[event] --> v[view] --> t
    e -. "automation not drawn" .-> c
    e -.-> t
    c -->|"what it returns, without an event"| v
```

Each flow says whether the text **states** it or the reader **infers** it from the order. A stated flow has to be right. An inferred one is a reading of the order, and an event may have two readings ([EM-R8](#em-r8)).

**Slices and timelines.** A slice is a named group of blocks and their flows, as the author cut it. A timeline is an ordered list of slices, without branches; a slice may be in several, or several times in one. A model without timelines has one, with every slice in order; slices that no timeline names form one more.

Everything has its file, line and column in the original text.

<a id="em-r14"></a>
### EM-R14 (proposed). The patterns are worked out from the flows, not written

| Pattern | Flows |
| --- | --- |
| state change | trigger → command → events, or a view ([EM-R21](#em-r21)), or both |
| state view | events → view |
| automation | event, or a view, → automation → command → events |
| translation | the same, starting from an event or a system from outside |

A slice may have more than one, because formats cut in different places: in Emlang "Book a slot" is usually a change and the view that shows it, and in TEML they are two slices. The checks look at patterns and flows, never at how the author cut the slices.

<a id="em-r15"></a>
### EM-R15 (proposed). The link to the ZDL is ours, and apart from the model

Event Modeling knows nothing of ZDL. What a block refers to is a separate reference: module, service and name, taken from the context and the name of the block by a convention of each reader. A format without services gives a reference without service: it is then the only method with that name in the module, and an error, `em.name-ambiguous`, when there are several. So a model can be read, drawn or exported without any ZDL.

<a id="em-r16"></a>
### EM-R16 (proposed). What each format gives

| Concept | Emlang | Mermaid, evml | TEML | JSON schema | HCL |
| --- | --- | --- | --- | --- | --- |
| person | `t: Actor/Screen` | `ui` | `screen` with `actor` | screen, actors of the slice | `screen`, `actor` |
| automation | an event followed by a command | `pcr` in Mermaid | `automation` | `AUTOMATION` | `processor` |
| external | none | `External.` in Mermaid | `system` | context `EXTERNAL` | external context |
| flows | inferred from the order | inferred, or stated with `->>` | stated | stated | stated |
| fields | of commands and views, by our convention | free data | typed | typed | typed |
| context | before the `/` | before the `.` | none; aggregates | `context` | `bounded_context` |

It is the test of the design: a column that needed something new in the model would mean that the model is wrong. Mermaid and Emlang have a reader; the others are read from their documents, not tried. One gap is known: TEML names no context, so its blocks would have no module to refer to ([EM-R15](#em-r15)) and nothing would be checked. Its reader would need a convention for it; the model does not change.

**Left out until something uses it**, and each can be added without changing what there is: examples (given, when, then, and the errors of a command), chapters, and where each field comes from. The original asks that every field has an origin and a destination; [EM-R9](#em-r9) checks one part of it.

<a id="em-json-schema"></a>
**The JSON schema, field by field** (asked by the owner, 2026-12-29). [event-modeling-spec](https://github.com/dilgerma/event-modeling-spec) calls itself the official schema; it is the exchange format of eventmodelers.ai, and it changes: the version read is that of 2026-12-20. Compared on paper, with no reader written.

*Reading it into our model fits*, without a new concept: `screens`, `processors`, `commands`, `events` and `readmodels` are our blocks; `dependencies` are stated flows, also between slices; `modelContext`, `aggregate` and `service` give the reference to a ZDL; `chapters` and `index` give the timelines. What our model has no place for:

| In the schema | Today | It matters |
| --- | --- | --- |
| `optional` of a field | lost: only the ZDL says it | without a ZDL, to know what a form requires |
| closed values of a field (`fieldTags`) | lost, as an enum of the ZDL | without a ZDL, the hints of a form |
| `description` of an element | lost, as the javadoc of the ZDL | without a ZDL, the texts of the map |
| `listElement` of a read model | lost: a list is known by its name ([NAV-R16](navigation-map.md#nav-r16)) | without a ZDL, list or detail |
| `subfields` at any depth | one level, and only inside a list | nested data |
| `specifications` (given, when, then, errors) | left out, as said above | without a ZDL, the errors of a command |
| which actor uses a screen, when the slice has several | the actor is null | the band of the screen in the map |
| `status`, `assignee`, `prototype`, `interactionModel`, prompts and comments | left out | only for the tool that wrote them |

The first five are optional data of a block or a field, null when the text does not say them, as all the others. In each the ZDL goes first.

*Writing it from our model* needs decisions, not only fields: it wants one pattern in each slice, so ours are cut by [EM-R14](#em-r14); a type from a closed list, with `Custom` for the rest; and an id for each element. That the flow is inferred, and what a file had that our model leaves out, do not survive. The schema admits a command that goes to a read model ([EM-R21](#em-r21)); whether their tools do is not known. Work: [EM/8 to EM/10](../work/backlog.md#em-json-schema).

<a id="em-r2"></a>
### EM-R2 (proposed). A format is one reader, and nothing else knows it

A reader is where the order of a format becomes flows. It says its id (`emlang`), recognises its files, and turns a text into the model plus the problems it found reading. Adding a format is adding a reader: no check, no host and no rule id changes. The checks do not import any reader, and a test fails if they do. A test with a second reader, for a format with stated flows, one pattern in each slice and no services, gives the same findings for the same process. ZenWave may have its own language one day: it would be one more reader.

<a id="em-r3"></a>
### EM-R3 (proposed). Every finding says the format and the place in the original file

A finding has rule id, severity, message, format id, and file, line, column and end column (counted in characters) of what is wrong: the name for a wrong name, the datum for a wrong datum. *Example:* `emlang`, `booking.em.yaml:21:10`, "Command 'bookSlott' is not in service MyBookingsService of Bookings".

## Reading Emlang

<a id="em-r4"></a>
### EM-R4 (proposed). `*.em.yaml` and `*.em.yml` are Emlang, and the reader is chosen by content

A file with that name whose root has `slices`, `timelines` or `imports` is Emlang; any other key of the root is an `em.format-unknown` at that key, and the rest is read. One that no reader recognises gives one error, `em.format-unknown`, which lists the formats known. Other YAML files are never read as event models.

<a id="em-r5"></a>
### EM-R5 (proposed). We read what we use and ignore the rest that Emlang allows

- All the spellings of a kind (`c`, `cmd`, `command`), slices as a list or with `steps`, several documents in a file.
- `Module/Service.method` for commands and views, `Module/Event` for events. The module is the text before the first `/`. A name without its module is an error, `em.name`.
- A view right after a command is what comes back from it, as in Mermaid ([EM-R21](#em-r21)).
- `props` of a command are its input data, and those of a view are what it shows ([EM-R19](#em-r19)). **This is our convention**: Emlang gives `props` no meaning. A value that is not text gives a datum without type.
- A file where no command, view or event has a module is a sketch, as in [EM-R17](#em-r17). The service may be left out, `Bookings/bookSlot`, by the rule of [EM-R15](#em-r15).
- Its flows are inferred from the order inside a slice: a trigger goes to the next command; a command to the events after it, up to the next command or trigger; the events before a command, back to the previous command or trigger, to that command, also with a view in between; the events before a view, up to the previous view, to that view; a view to the next trigger of the slice, and a view written between a trigger and its command to that trigger, because it is what the person has on the screen. An event between two commands gets both flows.
- Ignored without a finding: `tests`, exceptions, `props` of other elements.
- `imports` is an error, `em.imports-unsupported`, on its line: ignoring it would give false findings. The rest of the file is still read.
- Text that is not YAML or not the shape of Emlang is an error, `em.syntax`. A timeline that names a slice that does not exist is `em.slice-missing`. The rest of Emlang's own rules belong to `emlang lint`.

## Reading Mermaid

Tried on 2026-12-25 with a throwaway reader: same blocks and flows as the parser of Mermaid 13 in the 71 valid files of its own tests that were compared, and the same findings as Emlang on the two models of Arcadia.

<a id="em-r17"></a>
### EM-R17 (proposed). An `eventmodeling` diagram is an event model, and its flows are the arrows that Mermaid draws

- `*.mmd` and `*.mermaid` whose diagram starts with `eventmodeling`, after front matter, directives and comments. Any other diagram is not an event model and gives nothing, not `em.format-unknown`.
- `ui Actor.Screen` is a person, `pcr` an automation, `cmd` a command, `rmo` a view, `evt` an event; the long forms too.
- Commands and views are `Module.name` or `Module.Service.name`, events `Module.Event`. The short form is the usual one, because Mermaid draws a lane for each module only with two parts; the service is needed when several have that name ([EM-R15](#em-r15)). An event of `External` comes from outside and is not looked for in a ZDL.
- **Flows.** `->>` states one, for each frame that it names. A frame without it gets the inferred one of Mermaid: from the nearest earlier frame of another lane, none for the first frame and for `rf`. What we check is what the person sees drawn. An arrow between two kinds that Event Modeling does not join, such as two events, is no flow of the model.
- **A diagram where no command, view or event has a module is a sketch**, or an example of Mermaid: it is read and not checked against any ZDL. As soon as one of them has its module, the ones without are `em.name`.
- An event to which no command has an arrow is the warning `em.event-without-command`, because nobody can check who emits it. The usual cause is a second ending, or a second event of another module, without its `->>` to the command. Not for the first frame, nor for `rf`, which say that the event had already happened, nor for an event of `External` or one without its module.
- A view drawn after a screen, `ui` then `rmo`, is what that screen shows: it goes to the screen, against the arrow. A command drawn from such a view is asked for by that screen. When the view goes on to a later screen, `ui`, `rmo`, `ui`, the first screen only asks for it: the person goes from one to the other, and only the second shows it ([NAV-R23](navigation-map.md#nav-r23)).
- **A view right after a command is what comes back from it**, without `->>` ([EM-R21](#em-r21)). It is the one flow that is read in another way than Mermaid draws it: with the command and the view in one lane, Mermaid draws the arrow from the screen. Writing `->>` makes the drawing right too.
- The data of a command, inline or in its `data` block, are its input, as `name: Type`. A value that is not the name of a type gives a datum without type.
- A slice starts at each `ui`, `pcr` and `rf`. The diagram has no slices of its own, and nothing depends on where they are cut but what is seen before ([EM-R9](#em-r9)).
- `note`, `gwt`, `entity` and titles are read and ignored.
- What Mermaid rejects is `em.syntax`, at its place, and so are a `->>` to a frame that does not exist or comes later, and a `[[name]]` without its `data`, which Mermaid leaves out of the drawing. The rest of the diagram is still read.

Several endings of one command need no repetition: each event states where it comes from.

```text
tf 04 cmd OrdersCheckout.startOrderCheckout
tf 05 evt PaymentsProcessing.PaymentCaptured ->> 04
tf 06 rmo OrdersCheckout.getOrder
tf 07 evt OrdersCheckout.StockUnavailable ->> 04
tf 08 rmo CatalogProducts.listProductsOnSale
```

Two arrows to one command say that both events lead to it. They do not say whether it waits for both or reacts to either, so no check reads a join in them: that is what a ZFL says.

<a id="em-r18"></a>
### EM-R18 (proposed). In Markdown, each `mermaid` fence with an event model is a part of one model

- A `*.md` file is read for its fences marked `mermaid` that hold an event model. Everything else in it is ignored, other diagrams included. A file without any gives nothing.
- The file is **one person and one task**: its fences, in order, are one timeline, so that what a fence shows has been seen in the next ones. Alternative endings of one command go in the same diagram, with `->>` ([EM-R17](#em-r17)), not in a fence each. Each fence has its own frame numbers. The name of its slices starts with the heading before it.
- Fences in lists and quotes, with backticks or `~~~`, and one that is still open at the end of the file, are read. A fence inside another is text.
- The places of the findings are those of the Markdown file.

Reading Markdown is apart from reading Mermaid: it takes the islands out of a file and gives each to the reader of its format. No other Mermaid diagram is read: a flowchart or a sequence diagram has no words for a command or an event, so its meaning would be a convention of ours.

## Finding the ZDL of a module

<a id="em-r6"></a>
### EM-R6 (proposed). A module is the ZDL whose `id` ends in its name

The host supplies the ZDLs it has; the library chooses. Case, `-`, `_`, `.` and spaces do not count. The last part of the `id` matches, and so do the last parts together.

- `Bookings` is the ZDL with `id "urn:io.zenwave360.examples.sportslot:bookings"`.
- `Checkout` and `OrdersCheckout` are both `urn:com.arcadiaeditions:orders:checkout`.
- When two ids match, it is an error, `em.module-ambiguous`, which gives both: write the longer name.
- When several files have the same `id` (copies in worktrees or examples), the one that shares the longest path with the event model wins; on a tie, it is ambiguous.
- A ZDL without `id` is matched by its file name, without the ending `-domain-model` or `domain-model`.
- A name that is the whole `id`, or the whole file name of a ZDL without `id`, wins over one that is only the end of another.
- No match is `em.module-missing`. When the host has no ZDL at all it is an info, not an error: the model comes before its ZDLs. In the terminal, a `zdlFiles` that has none is a failure of the tool, so that a wrong path does not pass a gate. A ZDL with syntax errors is `em.zdl-invalid`. Either is reported once per module, and nothing else about that module is.

Hosts do not offer ZDLs or ZFLs in folders that start with `.`, nor in `target`, `build` and `node_modules`, unless the event model is inside one of them or the user names the file.

## The checks

<a id="em-r20"></a>
### EM-R20 (proposed). The lane may be the aggregate

In Event Modeling a lane is a stream or a system, and a stream is usually an aggregate. So what goes before the `.`, or the `/` in Emlang, is a module or an aggregate (owner, 2026-12-27). Each diagram chooses: modules for a process between modules, aggregates for the detail of one.

- A module goes first, by [EM-R6](#em-r6). When no module has the name, it is the aggregate of a service, `service CustomerService for (Customer)`, in the ZDLs of the host. Case, `-`, `_` and spaces do not count.
- A command or a query of an aggregate is one of a service of that aggregate; in another service of the module it is `em.command-missing` or `em.view-missing`. Its events are those of the module, since a ZDL does not say whose an event is.
- When several ZDLs have the aggregate, the one that shares the longest path with the event model wins. On a tie it is `em.module-ambiguous`, which gives both, and the module goes before with a `_`: `Shop_Customer`. Mermaid has no lane inside another, and takes no `/`.
- Without its ZDL, it is `em.module-missing`, as any name.

*Example:* `Customer.changeEmail` and `Shop.changeEmail` are the same command, `changeEmail` of `CustomerService` in the ZDL of the shop.

<a id="em-r21"></a>
### EM-R21 (proposed). A command may go to a view without an event

ZenWave does not do event sourcing: an event is written when it is public, that is, when the ZDL publishes it in `withEvents` and anyone may subscribe, even if nobody does today (owner, 2026-12-27). A person, a command, what comes back and a screen are a whole model. Nothing asks for an event.

```text
tf 01 ui  Clerk.CustomerPage
tf 02 cmd Customer.changeEmail { id: String, email: String }
tf 03 rmo Customer.CustomerOutput
tf 04 ui  Clerk.CustomerPage
```

**The order is that of time** (owner, 2026-12-27): `ui`, `cmd`, its `evt`s, `rmo`, `ui`. The events are a branch of the command and nothing comes out of them, so the events and the view both have `->>` to the command. An event of what the system does later, in a `@listener` or a ZFL behind the command, goes at the end. It is a convention and not an error: with the event after the last screen, or without `->>` in the view, it is still valid.

```text
tf 01 ui  Citizen.MyBookings
tf 02 cmd Booking.cancelBooking { id: String }
tf 03 evt Booking.BookingCancelled ->> 02
tf 04 rmo Booking.listMyBookings ->> 02
tf 05 ui  Citizen.MyBookings
```

What comes back is one of two, and its name says which:

| View | What it is | In the page |
| --- | --- | --- |
| `Customer.CustomerOutput` | the **response**: a type, the one that the command returns | shows it, without another call |
| `Customer.getCustomer` | a **redirect**: a query | goes there and loads |

- With a ZDL, a view is a query when the module has a method with that name, and otherwise a type of the ZDL. Without one, a name that starts with a capital letter is a type.
- A type has to be the one that the command returns, or one of its result union. When it is not, it is the error `em.response-type`, which says what the command returns, or that it returns nothing. Whether it is one or a list is in the ZDL.
- It is the type of the command before it, also with the events of that command in between. A type that no command goes to is `em.response-type` too: what a screen loads by itself is a query.
- The views written in a row after a command all come back from it. A view after an event is still what that event changes.
- The fields that a view writes ([EM-R19](#em-r19)) are compared with the type.

<a id="em-r7"></a>
### EM-R7 (proposed). Errors: what contradicts the ZDL

| Rule id | When |
| --- | --- |
| `em.service-missing` | the module has no such service |
| `em.command-missing` | the service has no such command |
| `em.view-missing` | the service has no such query, nor the module such a type ([EM-R21](#em-r21)) |
| `em.event-missing` | the module has no such event |
| `em.event-not-emitted` | [EM-R8](#em-r8) |
| `em.input-unknown` | the command does not take that datum |
| `em.input-type` | the command takes it with another type |
| `em.response-type` | [EM-R21](#em-r21) |
| `em.input-required` | the command declares input data and leaves out a required one |

The input of a command is `id`, when it takes it, and the fields of its input type, those brought by `@copy` included. A ZDL gives no type to `id`, so its type is not checked. A field that is a list is `Type[]`. A command without input data gives none of the last three.

<a id="em-r8"></a>
### EM-R8 (proposed). The flow from a command to an event has to be true

It is true when:

1. the command emits the event: it is in its `withEvents` or in its outcomes ([CO rules](../dsl-kotlin/command-outcomes.md)); or
2. the command leads to it through automatic steps ([EM-R13](#em-r13)).

When it is not, it is `em.event-not-emitted`, and the message says that neither the command nor any flow after it emits the event. An inferred flow that is not true gives no finding when the event has another inferred flow, to a command that reacts to it by a `@listener` or in a ZFL. *Example:* in `BookingConfirmed`, `recordBooking`, `BookingRecorded`, `BookingModified`, `recordBookingModification`, the fourth is not emitted by `recordBooking`, but the last command listens to it. The same when its other inferred flow goes to a view and there is an earlier view between the command and the event: the event is only what the second view reads.

**What is not known gives no finding.** When a block could not be found in its ZDL, that has its own finding, and its flows are neither true nor false: they give no `em.event-not-emitted`, and no chain of [EM-R10](#em-r10) is built through its inferred flows. When the search for a path meets a module whose ZDL cannot be read, or one that the host does not have, `em.event-not-emitted` is not given either. So one mistake gives one finding, also while someone is typing.

<a id="em-r13"></a>
### EM-R13 (proposed). A step may stand for a whole flow

An event model may treat as atomic what is eventually consistent behind it (owner, 2026-12-25). *Example:* the slice `StartOrderCheckout`, then `OrderConfirmed`, is right although a ZFL reserves the stock and authorizes the payment in between.

A command leads to an event when a path joins them: the command emits an event, a policy of a ZFL or a `@listener` of a ZDL runs another command on it, what that command calls counts too, and so on until one emits the event. The path only has to exist; conditions and timers on it are not evaluated, that is the work of the [flow explorer](../dsl-kotlin/flow-explorer.md). A flow that the command's module starts with a `start` of the same name as the command counts as run by it.

The host supplies the ZFLs it has, as it does the ZDLs. A system of a ZFL is the module of its `@zdl` file, or the one with its name by the matching of [EM-R6](#em-r6). A ZFL that cannot be parsed is left out: its own linter reports it.

<a id="em-r9"></a>
### EM-R9 (proposed). Warnings: what a person decides

| Rule id | When |
| --- | --- |
| `em.input-not-shown` | a command needs data that no earlier view of the timeline shows. Only for a command that a person asks for. It may be right: the person types it |
| `em.view-changes-state` | a view is a method with events or a `@transition` |
| `em.belongs-in-zfl` | automatic work that needs a ZFL and is in none, [EM-R10](#em-r10) |

An earlier view is one of an earlier slice of the timeline, or one that leads to the command by flows in its own slice. In a format where nobody is said to ask for a command, it is not checked.

`em.input-not-shown` is one finding per command, which names all the data missing, not one per datum. A view shows the fields of what it returns, those of nested types included; an entity also shows its `id`. `bookingId` and the `id` of a Booking are the same datum, and a view that shows `bookingId` also shows the `bookingIds` that a command takes. The same finding in several timelines is given once.

*Example:* `bookSlot` requires `acceptedUsageRulesVersion`, and no view of the citizen shows the usage rules or their version.

A view is not required to be a "query" as diagrams count them: `listMyBookings` has `@calls` and is still a view.

<a id="em-r19"></a>
### EM-R19 (proposed). A view may write what it shows

The fields of a view are optional, in its `props` in Emlang and in its data in Mermaid, as `name: Type`. They let a model be read, and [drawn as screens](navigation-map.md#nav-r15), before its ZDL exists.

- The event model does not say whether a field is required: the ZDL does, with `required`, and a field without it is optional (owner, 2026-12-26). There is no mark for it. `name?: Type`, as TypeScript writes it, is read as `name: Type`.
- `Type[]` is an array. An array with its fields is `bookings: [{ startsAt: LocalDateTime, status: String }]`, one level deep.
- When the ZDL has the view, a field that it does not return is the warning `em.output-unknown`, and one with another type, `em.output-type`. A view may leave fields out: there is no finding for the ones that it does not write.
- The advice, in the guides and not a check: once the ZDL exists, take the fields out of the views, since the ZDL has them.

<a id="em-r10"></a>
### EM-R10 (proposed). A chain of automatic steps has its detail in a ZFL

A command is automatic when an event or an automation goes to it, and no person or external system does. A chain is an automatic command whose event goes to another automatic command. The event model may show it, as a summary, but it is a process that the system coordinates: `em.belongs-in-zfl` is the warning for each command of a chain, after the first, that no ZFL runs on that event. The chain is followed by the event of the ZDL, also from one slice to another, and only through flows that are true ([EM-R8](#em-r8)). A command run by an event from outside is a translation and starts no chain.

When a command reacts, by a `@listener` or in a ZFL, to one of the events that go to it, the inferred flows from its other events do not count: they come only from the order. Stated flows always count. *Example:* in `BookingRecorded`, `BookingModified`, `recordBookingModification`, only the second runs the command.

A single reaction needs no ZFL, also when it goes from one module to another: the `@listener` of the ZDL says it. *Example:* `BookingConfirmed` of Bookings, then `NotificationService.sendNotification` of Notifications. This replaces the rule of the same day by which crossing modules was enough (owner, 2026-12-25, after trying it: it asked for ZFLs that only repeated a `@listener`).

When to write a ZFL, for a person: when the business needs the system to wait, retry, join, undo or keep an order between steps. The checks only see the chain.

## Hosts

<a id="em-r11"></a>
### EM-R11 (proposed). From a terminal: `Lint` with `eventModelFile`

`jbang zw -p Lint eventModelFile=<file> [zdlFiles=<files or folders>] [zflFiles=<files or folders>] [format=json] [strict=true]`, with the report and exit codes of the ZDL and ZFL linters. Without them it offers the ZDLs and the ZFLs under the working folder. The JSON report has the format id of each finding. `lint-zdl.sh` of zenwave-sdd takes `*.em.yaml`, `*.em.yml`, `*.mmd` and `*.md` beside the other models; as with ZFL, their warnings never fail the run.

<a id="em-r12"></a>
### EM-R12 (proposed). In the editor: the same findings, as diagnostics

The server publishes them for an open event model, and again when the model, one of its ZDLs or a ZFL changes, open or on disk. The range is the one of [EM-R3](#em-r3), the code is the rule id, and the source is `zenwave`. The file keeps its language in the editor, YAML, Mermaid or Markdown, so its colours and other extensions still work. In Markdown nothing is published outside the fences with an event model, and a file without one costs only the search for a fence. Where the server cannot list all the files, as in the browser, `em.module-missing`, `em.event-not-emitted` and `em.belongs-in-zfl` are not given: what is not known gives no finding ([EM-R8](#em-r8)).

## Not now

- Showing the link with ZFL: from a step to the flow behind it, and back. The checks already use it ([EM-R13](#em-r13)); no syntax is needed.
- Diagrams, the dossier, hover, completion and going to the ZDL from a name.
- A chain that goes through a view (event, view, automation, command): the model does not say which event of the view runs the command.
- Other formats, or one of our own; `imports`; examples.
