# Event Modeling

<a id="event-modeling"></a>

**Status:** rules *proposed*, from the owner's brief and answers of 2026-12-25. Work: [EM/1 to EM/6](../work/backlog.md).

## What it is

An event model describes the processes a **person** drives: they see something, decide, act and see the result. [ZFL](../dsl-kotlin/zfl-language.md) keeps the processes the **system** drives. One step of an event model may stand for several automatic steps that a ZFL has in detail: the person sees one thing happen ([EM-R13](#em-r13)). ZenWave reads an event model and checks it against the ZDLs and the ZFLs, in the editor and from a terminal.

The model is written in someone else's format. The first is [Emlang 1.2](https://emlang-project.github.io/spec-1.2.html) (YAML). It is young and we do not commit to it or to any other: each format is a reader of one intermediate model, and the checks know only that model ([decision 0028](../decisions/0028-event-modeling-formats-are-readers.md)).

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

<a id="em-r1"></a>
### EM-R1 (proposed). A model has slices, timelines and four kinds of element

| Kind | Name | In the ZDL |
| --- | --- | --- |
| trigger | actor and screen, free text | nothing |
| command | module, service, command | a method of that service |
| event | module, event | an event of that module |
| view | module, service, query | a method of that service |

A **slice** is an ordered list of elements. A **timeline** is an ordered list of slices; a slice may be in several, or several times in one. A model without timelines has one, with every slice in order; slices that no timeline names form one more. A command may have **input data**: name and type.

The model says which format it came from, and every slice, timeline entry, element and input datum has its file, line and column in the original text.

<a id="em-r2"></a>
### EM-R2 (proposed). A format is one reader, and nothing else knows it

A reader says its id (`emlang`), recognises its files, and turns a text into the model plus the problems it found reading. Adding a format is adding a reader: no check, no host and no rule id changes. The checks do not import any reader, and a test fails if they do.

<a id="em-r3"></a>
### EM-R3 (proposed). Every finding says the format and the place in the original file

A finding has rule id, severity, message, format id, and file, line, column and end column of what is wrong: the name for a wrong name, the datum for a wrong datum. *Example:* `emlang`, `booking.em.yaml:21:10`, "Command 'bookSlott' is not in service MyBookingsService of Bookings".

## Reading Emlang

<a id="em-r4"></a>
### EM-R4 (proposed). `*.em.yaml` and `*.em.yml` are event models, and the reader is chosen by content

A file with that name whose root has only `slices`, `timelines` or `imports` is Emlang. One that no reader recognises gives one error, `em.format-unknown`, which lists the formats known. Other YAML files are never read as event models.

<a id="em-r5"></a>
### EM-R5 (proposed). We read what we use and ignore the rest that Emlang allows

- All the spellings of a kind (`c`, `cmd`, `command`), slices as a list or with `steps`, several documents in a file.
- `Module/Service.method` for commands and views, `Module/Event` for events. The module is the text before the first `/`. A name without its module or, in commands and views, without its service is an error, `em.name`.
- `props` of a command are its input data. **This is our convention**: Emlang gives `props` no meaning. A value that is not text gives a datum without type.
- Ignored without a finding: `tests`, exceptions, `props` of other elements.
- `imports` is an error, `em.imports-unsupported`, on its line: ignoring it would give false findings. The rest of the file is still read.
- Text that is not YAML or not the shape of Emlang is an error, `em.syntax`. A timeline that names a slice that does not exist is `em.slice-missing`. The rest of Emlang's own rules belong to `emlang lint`.

## Finding the ZDL of a module

<a id="em-r6"></a>
### EM-R6 (proposed). A module is the ZDL whose `id` ends in its name

The host supplies the ZDLs it has; the library chooses. Case, `-`, `_`, `.` and spaces do not count. The last part of the `id` matches, and so do the last parts together.

- `Bookings` is the ZDL with `id "urn:io.zenwave360.examples.sportslot:bookings"`.
- `Checkout` and `OrdersCheckout` are both `urn:com.arcadiaeditions:orders:checkout`.
- When two ids match, it is an error, `em.module-ambiguous`, which gives both: write the longer name.
- When several files have the same `id` (copies in worktrees or examples), the one that shares the longest path with the event model wins; on a tie, it is ambiguous.
- A ZDL without `id` is matched by its file name, without the ending `-domain-model` or `domain-model`.
- No match is `em.module-missing`. A ZDL with syntax errors is `em.zdl-invalid`. Either is reported once per module, and nothing else about that module is.

Hosts do not offer ZDLs or ZFLs in folders that start with `.`, nor in `target`, `build` and `node_modules`, unless the event model is inside one of them or the user names the file.

## The checks

<a id="em-r7"></a>
### EM-R7 (proposed). Errors: what contradicts the ZDL

| Rule id | When |
| --- | --- |
| `em.service-missing` | the module has no such service |
| `em.command-missing` | the service has no such command |
| `em.view-missing` | the service has no such query |
| `em.event-missing` | the module has no such event |
| `em.event-not-emitted` | [EM-R8](#em-r8) |
| `em.input-unknown` | the command does not take that datum |
| `em.input-type` | the command takes it with another type |
| `em.input-required` | the command declares input data and leaves out a required one |

The input of a command is `id`, when it takes it, and the fields of its input type. A ZDL gives no type to `id`, so its type is not checked. A field that is a list is `Type[]`. A command without input data gives none of the last three.

<a id="em-r8"></a>
### EM-R8 (proposed). An event after a command is one that the command emits or leads to

It concerns the events after the first command of a slice, each against the closest command before it. The event is right when:

1. the command emits it: it is in its `withEvents` or in its outcomes ([CO rules](../dsl-kotlin/command-outcomes.md)); or
2. the command leads to it through automatic steps ([EM-R13](#em-r13)); or
3. it is between two commands and the second one reacts to it, by a `@listener` or in a ZFL. *Example:* in `BookingConfirmed`, `recordBooking`, `BookingRecorded`, `BookingModified`, `recordBookingModification`, the fourth is what the last command listens to.

Otherwise it is `em.event-not-emitted`, and the message says that neither the command nor any flow after it emits the event. Events before the first command are what it reacts to, or what a view is built from, and are not checked here.

<a id="em-r13"></a>
### EM-R13 (proposed). A step may stand for a whole flow

An event model may treat as atomic what is eventually consistent behind it (owner, 2026-12-25). *Example:* the slice `StartOrderCheckout`, then `OrderConfirmed`, is right although a ZFL reserves the stock and authorizes the payment in between.

A command leads to an event when a path joins them: the command emits an event, a policy of a ZFL or a `@listener` of a ZDL runs another command on it, what that command calls counts too, and so on until one emits the event. The path only has to exist; conditions and timers on it are not evaluated, that is the work of the [flow explorer](../dsl-kotlin/flow-explorer.md). A flow that the command's module starts with a `start` of the same name as the command counts as run by it.

The host supplies the ZFLs it has, as it does the ZDLs. A system of a ZFL is the module of its `@zdl` file, or the one with its name by the matching of [EM-R6](#em-r6). A ZFL that cannot be parsed is left out: its own linter reports it.

<a id="em-r9"></a>
### EM-R9 (proposed). Warnings: what a person decides

| Rule id | When |
| --- | --- |
| `em.input-not-shown` | a command needs data that no earlier view of the timeline shows. It may be right: the person types it |
| `em.view-changes-state` | a view is a method with events or a `@transition` |
| `em.belongs-in-zfl` | automatic work that needs a ZFL and is in none, [EM-R10](#em-r10) |

`em.input-not-shown` is one finding per command, which names all the data missing, not one per datum. A view shows the fields of what it returns, those of nested types included; an entity also shows its `id`. `bookingId` and the `id` of a Booking are the same datum. The same finding in several timelines is given once.

*Example:* `bookSlot` requires `acceptedUsageRulesVersion`, and no view of the citizen shows the usage rules or their version.

A view is not required to be a "query" as diagrams count them: `listMyBookings` has `@calls` and is still a view.

<a id="em-r10"></a>
### EM-R10 (proposed). Automatic work of several steps, or that crosses modules, has its detail in a ZFL

A command is automatic when the closest trigger, command or event before it in its slice is an event. It needs a ZFL when it is in another module than the event before it, or when its slice has more than one automatic command (owner, 2026-12-25). The event model may still show it, as a summary.

The warning `em.belongs-in-zfl` is for an automatic command that needs a ZFL and that no ZFL runs on that event. *Example:* `BookingConfirmed` of Bookings, then `NotificationService.sendNotification` of Notifications, when no flow has `when BookingConfirmed do sendNotification`. A single reaction inside one module needs none.

## Hosts

<a id="em-r11"></a>
### EM-R11 (proposed). From a terminal: `Lint` with `eventModelFile`

`jbang zw -p Lint eventModelFile=<file> [zdlFiles=<files or folders>] [zflFiles=<files or folders>] [format=json] [strict=true]`, with the report and exit codes of the ZDL and ZFL linters. Without them it offers the ZDLs and the ZFLs under the working folder. The JSON report has the format id of each finding. `lint-zdl.sh` of zenwave-sdd takes `*.em.yaml` and `*.em.yml` beside the other models; as with ZFL, their warnings never fail the run.

<a id="em-r12"></a>
### EM-R12 (proposed). In the editor: the same findings, as diagnostics

The server publishes them for an open event model, and again when the model, one of its ZDLs or a ZFL changes, open or on disk. The range is the one of [EM-R3](#em-r3), the code is the rule id, and the source is `zenwave`. The file keeps the YAML language of the editor, so its colours and other YAML extensions still work.

## Not now

- Showing the link with ZFL: from a step to the flow behind it, and back. The checks already use it ([EM-R13](#em-r13)); no syntax is needed.
- Diagrams, the dossier, hover, completion and going to the ZDL from a name.
- Other formats, `imports`, tests and examples.
