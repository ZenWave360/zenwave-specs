# Navigation map

<a id="navigation-map"></a>

**Status:** built 2026-12-26 in local branches `feature/navigation-map` of dsl-kotlin, vistas, zenwave-lsp and VS Code, not merged or published. The rules are *proposed*. The answers to NAV-Q1 to NAV-Q6 are an agent's, for the owner to confirm: [Decisions](#decisions). On 2027-01-01 the owner decided how a screen looks, its links, buttons and diagrams: [NAV-R10](#nav-r10), [R11](#nav-r11), [R12](#nav-r12), [R15](#nav-r15), [R18](#nav-r18), [R19](#nav-r19), [R20](#nav-r20), [R23](#nav-r23) and [R25](#nav-r25) have it, built that day in local branches ([NAV/28 to NAV/30](../work/backlog.md#navigation-screen)). Work: [NAV/1 to NAV/5](../work/backlog.md#navigation-map). Origin: the [brief](../work/navigation-map-brief.md) and a throwaway prototype tried on Pista Aberta.

## What it is

The screens of a system, what each one shows, what a person can do there and where each result leads, worked out from its [event models](event-modeling.md) and its ZDLs. A person sees it as wireframes, zooms and clicks through them. An agent reads the same graph as JSON. Nobody writes or edits it, and it needs no new syntax or annotation.

It is for reviewing a spec before there is an application: *what does the citizen see after booking, and can they reach it?*

## Who owns what

| Repository | Owns |
| --- | --- |
| dsl-kotlin, module `dsl-eventmodeling` | the graph, its findings, its JSON and its Mermaid diagram. It reads no files |
| zenwave-lsp | finding the files, the request, the places as URIs |
| zenwave-architectural-vistas | the page: layout, wireframes, zoom, walking through |
| VS Code | opening the page, and going to the source |

As with the event models, a screen, a transition, a finding or a message decided outside dsl-kotlin is a mistake.

## The graph

<a id="nav-r1"></a>
### NAV-R1 (proposed). One map is the event models of one folder, of one file or of a project

The map joins the event models directly in a folder, not in its subfolders, because the same process may be there in another format. *Example:* Pista Aberta has six in `docs/eventmodeling/`, and copies in `emlang/`, `evml/` and `teml/`. It works from the [intermediate model](event-modeling.md#em-r1), so any format gives a map, and two formats of the same process give the same one. Sketches ([EM-R17](event-modeling.md#em-r17)) take part only when the folder has nothing else, so that a first model without modules has its map, and an example beside real ones does not get into theirs. A file that cannot be read is named in the result, and the others still give a map.

<a id="nav-r2"></a>
### NAV-R2 (proposed). A screen is the `Actor.Screen` of the event model

Its id is that name, and the same name in several files or fences is one screen. The pages that a generator makes, such as `bookingsList`, are not screens of their own: they are found through what they show ([NAV-R6](#nav-r6)). A screen shows the views that go to it, and the ones written in a row with them. What it shows is the union of all its appearances. No arrow joins two fences, or two slices: a screen that opens one and shows nothing anywhere takes the last views of the task before, if they are of the same person. A half-written name, without a screen, gives none.

Two kinds of screen are added, and each says where it comes from:

| Origin | When |
| --- | --- |
| `model` | the event model names it |
| `unnamed` | a view that a person sees and that no screen of that actor shows |
| `zdl` | the detail of a list, [NAV-R5](#nav-r5) |

<a id="nav-r3"></a>
### NAV-R3 (proposed). An action is a command on a screen

Only commands that a person asks for. The same command on two screens is two actions, and on the same screen in two journeys it is one. It has its input, the states in which it can be used (the `from` of its `@transition`), its results and its place in each source. A command that is in no ZDL is still an action, without input or errors, since its mistake has its own finding ([EM-R7](event-modeling.md#em-r7)).

A **journey** is the task of a heading in Markdown, and a timeline in the other formats. Each screen and action says its journeys.

<a id="nav-r4"></a>
### NAV-R4 (proposed). Each result leads to a screen

A result is an event of the command in the event model, what comes back from it without an event ([NAV-R18](#nav-r18)), or an error of its result union in the ZDL.

- **An event** leads to the screen that shows the views after it: one of the same journey first, then any of the same actor. The views after it are the ones it has a flow to, and the ones written in a row with them. So of two endings drawn one after the other, only those with an arrow to the view lead there. Several events of one command may lead to different screens, and one event leads to one: when two journeys disagree, the first in the order of [NAV-R9](#nav-r9). *Example:* `PaymentCaptured` to the order, `StockUnavailable` to the catalogue.
- **An error** leads to the page of `@ui(onFailure)`, and without it stays on the form, which is the default of [UN-R4](../roadmap/ui-navigation.md#un-r4). The graph says which of the two it is.

**Nothing is joined across a cut**: an `rf`, another fence, or another slice. There is one exception, for formats that cut a change and its view in two slices: when nothing follows the event in its slice and the next one of the timeline begins with a view, that view is what follows.

A screen that follows another in a journey, without an action that leads to it, is joined to it as `next`: the author wrote that the person goes on. An `rf` starts again, so nothing is `next` across it.

<a id="nav-r5"></a>
### NAV-R5 (proposed). From a list to its detail

When a screen shows a list, and its service has `@ui` and a query that takes an id and returns the same type, that query is the detail, and the list opens it. A method that looks like a command (`approveOrder(id) Order`) is not one: the method with `@get` goes first, then the one named as a query. If no screen of that actor shows it, a screen of origin `zdl` does. Nothing else is worked out without a command: tabs and menus are not drawn, and *back* belongs to the page that shows the map. The entries of an actor are the screens that open a journey.

<a id="nav-r6"></a>
### NAV-R6 (proposed). The event model decides where a success leads, and `@ui` is compared with it

`@ui` is not required. When the service has it, its page (`onSuccess`, or the default of [UN-R1](../roadmap/ui-navigation.md#un-r1)) is looked for among the screens of that actor: `…List` is the one with the list of that service, `…Details` the one with its detail, and a path the one with the service of that `@ui`. If it is another screen than the event model's, it is a finding, and the map follows the event model. A page that is on no screen is not compared, nor is one whose name fits no aggregate of the service.

*Example:* after `bookSlot`, Pista Aberta's event model shows `listMyBookings`, and its ZDL goes to the detail.

<a id="nav-r7"></a>
### NAV-R7 (proposed). Each datum of an action says where it comes from

| Origin | When |
| --- | --- |
| `shown` | an earlier view shows it, by the rule of [EM-R9](event-modeling.md#em-r9) |
| `typed` | the person knows it: text, a number, a date, a yes or no, an enum |
| `missing` | nobody can know it by heart: an `id`, a name that ends in `Id`, `Ids` or `Version`, or a type that is an entity. Never an enum or a yes or no |

An optional datum is never `missing`. What the screen of the action shows, in any file, counts as shown; what other screens show counts only when it comes earlier in the same file, since nothing says which file goes first. Only names are compared: a list of other people's bookings also shows a `citizenId`. The data inside a nested input are not looked at. *Example:* `registerCitizen` asks for eight data. `email` and `displayName` are typed; `privacyPolicyVersion` is missing, because no screen shows the policy.

This does not change `em.input-not-shown`, which lists both. A name is only a clue: `subject`, which comes from the session, is taken as typed.

<a id="nav-r8"></a>
### NAV-R8 (proposed). Findings

| Rule id | Severity | When |
| --- | --- | --- |
| `nav.destination-conflict` | warning | the event model and the ZDL lead to different screens ([NAV-R6](#nav-r6)). The message says whether the ZDL states it or it is the default |
| `nav.input-missing` | warning | a required datum is `missing` ([NAV-R7](#nav-r7)); one finding per action |
| `nav.view-without-screen` | warning | a screen of origin `unnamed` ([NAV-R2](#nav-r2)); one per view and actor |
| `nav.nothing-after` | info | an event of an action, seen by nobody afterwards; one per action, unless another of its events is |
| `nav.not-in-a-journey` | info | commands and queries of a service with `@ui` that no event model uses; one per service, which names them. Not those that run by themselves, by a `@listener`, a `@timer` or a ZFL, nor the details of [NAV-R5](#nav-r5). Only of the modules that the event models use, or whose ZDL is in their folder: the host may offer other systems |

Each has the screen, action or unused service it is about, and its place in a file: file, line, column and end column. The place is in the event model, except the last one, which is in the ZDL. They are shown on the map, not as diagnostics of the editor: they are about the whole folder. What is not known gives no finding, as in [EM-R8](event-modeling.md#em-r8). The findings of the event model itself are not repeated.

<a id="nav-r18"></a>
### NAV-R18 (proposed). The response of a command, a redirect, and the aggregate

From [EM-R21](event-modeling.md#em-r21) (owner, 2026-12-27).

- A view that comes back from a command is a result of the action, of kind `view`, and leads to a screen as an event does. When the view comes from an event, the result is the event. When it comes from the command, with its events in between or not ([the order](event-modeling.md#em-r21)), the result is the view, and an event with nothing after it is not a result: it would be a button that goes nowhere.
- **On the screen and in the form, such a result has the name of what the command publishes when it ends well**, `LoanRenewed`, as an event does, and not the one of the query. It has the one of the view when nothing is published, or when several views come back (*agent's detail*, 2027-01-01).
- Each result with a view after it says its `arrival`: `response` when the view is a type that the command returns, `redirect` when it is a query. *What it returns*, in the form, says it: *shows the answer* or *loads its data*. Without a ZDL it is known only for a view right after its command, by its name, and otherwise it is null. A generator can tell "stay and show the answer" from "go to a page that loads".
- A response without a screen after it stays on the screen of the command. It is no `nav.view-without-screen`.
- A response is a view of its screen, with the fields of its type, and a list when the command returns an array. When the screen has a query that returns the same type, that one already draws it, and the response is not drawn twice.
- **The states in which a command can be used are not part of its name** (owner, 2027-01-01; [NAV/27](../work/backlog.md#trial-35)). On the screen they are the title of a group of commands ([NAV-R11](#nav-r11)), and the form says them in a line: *Only when the Loan is ACTIVE*.
- Each action says its `aggregate`, the one that its command changes, from the ZDL. The card shows it whatever the lane is, module or aggregate. It is null without a ZDL, and when the service has several and the ZDL does not say which.

<a id="nav-r9"></a>
### NAV-R9 (proposed). The JSON is the contract, for the page and for agents

One object: `screens`, `sequences` ([NAV-R21](#nav-r21)), `actions`, `views`, `edges`, `unused`, `findings` and `files`, with stable ids and in a stable order, the one of the files by path and of what is inside them. Actions and views have a `label`, the name as the event model writes it: `Booking.bookSlot`. The fields that the page draws (name, type, enum values, required, description) are in the graph, so no reader needs the ZDLs. There is also a Mermaid flowchart of screens and actions, for a document.

<a id="nav-r15"></a>
### NAV-R15 (proposed). A map without ZDLs

An event model alone gives a map (owner, 2026-12-26): people who come from Event Modeling see their screens before any ZDL exists.

- **The ZDL goes first.** When a command or a view is in a ZDL, its fields are those of the ZDL. When it is not, they are the ones that the event model writes ([EM-R19](event-modeling.md#em-r19)), those of all its appearances together. Each action and view says which: `fieldsFrom` is `zdl`, `model` or null.
- **Fields are optional.** Without them the card is there, and says that its data are not written.
- [NAV-R7](#nav-r7) works the same with them: a view with its fields shows those, and one without them may show anything. What is required is in the ZDL ([EM-R19](event-modeling.md#em-r19)): without it, every field counts.
- What only a ZDL says is absent, and never guessed: errors, enum values, groups of states, descriptions, the icon of the diagram and the one of the ZDL. The lanes are drawn all the same ([NAV-R20](#nav-r20)).
- **Nobody said whether a result is a success** (owner, 2027-01-01). Those of a command that is in no ZDL have a neutral mark, •. ✓ and ✕ are only for a command that is in one. It is decided command by command, on the map, on the screen and in the form.
- **A screen says it once**, small and grey, below its commands, when one of them is in no ZDL, and the form of such a command says the same, also when the event model writes its data:

| | Notice |
| --- | --- |
| the map has no ZDL | Without a ZDL, errors and states are not known. |
| it has, but not for this command | `Catalogue.reserveBook` is in no ZDL: its errors and states are not known. |

With several such commands the notice names them all (*agent's detail*). There is no new syntax in the event model for failures or states.

**The design allows a map of its own, outside an editor and without our languages** (owner, 2026-12-29), for any format that has a reader. It is not work for now; it is what the pieces have to keep:

- the graph comes from the [intermediate model](event-modeling.md#em-r1), never from a format, and its library reads no files and runs in a browser;
- the page knows neither VS Code nor ZDL: it draws the graph, asks its host for the rest ([NAV-R12](#nav-r12)), and works with a host that opens no sources;
- everything of a ZDL or a ZFL in the graph may be null or empty, and the page leaves that part out.

<a id="nav-r16"></a>
### NAV-R16 (proposed). A list is what returns an array

- With a ZDL, a view is a list when its query returns an array, `Booking[]`.
- Any field that is an array is drawn as a table inside its card, with the fields of its type as columns, one level deep. So a result such as `{ total, bookings: Booking[] }` is a detail with a table. That table opens the detail of its elements, as the lists of [NAV-R5](#nav-r5) do.
- Without a ZDL nothing says what the view returns: an array field is a table, and a view without any whose name starts with `list` is a list. It is the only thing taken from a name.

## The ZDL is corrected from the event model

<a id="nav-r17"></a>
### NAV-R17 (proposed). The linter says a destination conflict on the ZDL, and gives the text that corrects it

The map follows the event model, but the pages are generated from the ZDL, so the ZDL has to say the same (owner, 2026-12-26).

- `nav.destination-conflict` is also a finding of the linter and of the editor, at the name of the command in the ZDL. The other findings of [NAV-R8](#nav-r8) stay on the map.
- It says both ways out: the `onSuccess` to write in the ZDL, and the line of the event model to change if the ZDL is the one that is right. *Example:* in Pista Aberta the four conflicts go to the detail in the ZDL and in the hand-written `docs/ui-screens.md`.
- It carries a **fix**, the exact edits of the ZDL, worked out in dsl-kotlin: a new `@ui(onSuccess: …)` above the command, or `onSuccess` added or replaced in the `@ui` that it has. With the edits applied the finding is gone and nothing else of the file has changed. No new syntax.
- There is no fix, and the message says why, when the events of the command lead to different screens, or when no page of the generator is that screen ([UN-R1](../roadmap/ui-navigation.md#un-r1), [UN-R6](../roadmap/ui-navigation.md#un-r6)).
- Nothing applies it alone. In the editor it is a quick fix, on the desktop: on the web the server cannot list the event models, so there the conflict is only on the map; in the terminal the finding prints it, and `format=json` has the edits.

## The page

<a id="nav-r10"></a>
### NAV-R10 (proposed). The map: all the screens at once, in cards of one size

Redesigned by the owner on 2026-12-27: the map is to find one's way, and a screen is read apart ([NAV-R19](#nav-r19)).

- One band for each actor, with its sequences ([NAV-R21](#nav-r21)). A screen is a card, and after it one card for the form of each action. What no journey uses goes apart, at the end.
- **Every card has the same width and height**, whatever is in it. It has, from top to bottom: a large title, readable with the whole map in view; the drawing of its archetype; and where one can go from it, small: first the **links** to go on without a command, `→ Free slots`, and then the **buttons** of its commands, blue, or the results of a form with their mark ([NAV-R15](#nav-r15)). The link and the button are the ones of the screen ([NAV-R11](#nav-r11)). When they do not fit, the last one says how many more there are and opens the card. A title that does not fit is cut after its last line, and is whole in the tooltip and for a screen reader.
- **The archetype says what kind of screen it is, not what it has.** It is the same drawing for all the cards of a kind, without names of fields:

| Archetype | When | Drawing |
| --- | --- | --- |
| list | one view, a list | a heading and rows |
| detail | one view, not a list | labels with their values |
| several | more than one view | one small block for each, list or detail, up to four |
| form | an action | boxes to fill in and a button |
| confirmation | an action that asks for nothing, or for one datum that was shown before | a short question and two buttons |
| service | what no journey uses | a stack of operations |
| not known | nothing says what it shows or asks for | an empty frame with a dashed border |

- The archetype comes only from what the graph has (the views and their `kind`, the action and its input). It is a drawing and not a fact of the graph, so the page chooses it.
- The word of the archetype is on the card too: a drawing alone is not read by everyone.
- **Clicking a card opens it** in the overlay, and a link or a button of a card opens what it leads to. The map does not move.
- The wheel zooms at the pointer, dragging moves, and *See all* returns to the whole. Dragging from a card moves the map and opens nothing.
- The arrows of errors are drawn on request, and always for the card that is marked.
- Everything can be done with the keyboard, and the colours are those of the theme of the editor.

<a id="nav-r19"></a>
### NAV-R19 (proposed). A screen opens over the map, and is walked there

Owner, 2026-12-27.

- The overlay has the wireframe ([NAV-R11](#nav-r11)) of one card, at its normal size, with scroll when it is long. **It has one width, 720 px,** and never more than the window; it is not resized or maximised (owner, 2027-01-01). The map stays behind, dimmed, with its place and its zoom.
- **One walks inside it:** a command to its form, a link or a result to its screen, *Cancel* back.
- **A result on the screen is a shortcut that leaves a trace** (owner, 2027-01-01). It goes straight to its destination, and the breadcrumbs include the form: *My loans › Loan.renewLoan › My loans*. *Back* goes to the form. A failure that stays on the form opens the form, which says so.
- **A form ends with the button of its command and, beside it, *Cancel*.** The button has the name that the event model writes, `Loan.renewLoan`, and so does the card, so that the source is easy to find (owner, 2026-12-30). Below, *What it returns* has every result with its destination, first the successes and then the failures; here a failure without a screen of its own says *stays on this form*. It is there although the screen has them too, because from the map one can open the form without seeing its screen. The button of the command goes to the screen of the success when there is only one, and to the results when there are several (*agent's detail*). A result that leads nowhere is drawn disabled, and says so.
- *Back* and the breadcrumbs, over the wireframe, go over what was walked since it was opened. *Back* on the first card closes it.
- It closes with the X of its corner, with a click outside it and with Escape. A drag that starts inside and ends outside does not close it.
- **On closing, the map is as it was**, with the last screen marked. Only when that card is out of sight the map moves to show it, with the same zoom. Opening it again starts another walk.
- **Where does this come from?** The small icon buttons, one for the ZDL and one for the event model, are in the overlay: on its heading, on each view and on the form of an action. Each opens its line. With several places in the event models, it offers them. A button without a place is not drawn (owner, 2026-12-26).
- **A third icon, beside those two, opens the diagram to the side,** in ZDL Diagrams ([MP-R25](../zenwave-platform-vscode/model-preview.md#mp-r25)) with that element chosen (owner, 2027-01-01): on each view of a screen, for its query, and on the form, for its command. The same editor is used again for the same ZDL, and the focus stays on the map. The diagram is not in the breadcrumbs. What has no diagram has no icon, and neither has a page whose host cannot open them ([NAV-R12](#nav-r12)). It replaces the links *Read model …* and *Command …*.
- It is a modal dialog for the keyboard and for a screen reader: the focus goes in, stays in, and returns to the marked card.

<a id="nav-r20"></a>
### NAV-R20 (proposed). Below the screens, the commands, the read models and the events

Idea of the owner, 2026-12-29: today the map has only the upper lane of an event model. Below each screen go the read models that it shows, in green, and below each form its command, in blue, and the events that it publishes, in orange. The arrows start where the model says; with our modeling rule the read model comes out of the command (owner, 2026-12-29).

A click opens over the map ([NAV-R19](#nav-r19)) a **sheet**, without a diagram (owner, 2027-01-01):

| Click on | Overlay | Icons |
| --- | --- | --- |
| a screen | its wireframe | the event model |
| a read model | what it asks for and its fields; the screens that show it; what updates it | its diagram, the ZDL, the event model |
| a command | its fields; its forms; what it publishes and shows | its diagram, the ZDL, the event model |
| an event | its fields; what publishes it and what it sets off: each ZFL flow that starts with it or waits for it with `when`, said apart, and the `@listener` commands, each with its button to its line | its diagram, the ZDL, the event model |

- The icon of the diagram is the one of [NAV-R19](#nav-r19). The diagrams are those of [ZD-R1](../dsl-kotlin/zdl-diagrams.md#zd-r1), also for a query, and [ZD-R2](../dsl-kotlin/zdl-diagrams.md#zd-r2).
- The note on the map has that icon too, when the pointer or the focus is on it, so a diagram opens without the sheet.
- These sheets are reached only from the map, and from them one can go on to a screen.
- **The Spec Tour keeps its diagrams inside the page** ([`diagram: yes`](spec-walkthrough.md)), because its author put them there (owner, 2027-01-01). So the graph keeps its `diagram` fields.

Decided by the owner, 2026-12-29:

- **NAV-Q7.** There is a way to expand only one lane (drill down), so the map does not grow for every screen at once.
- **NAV-Q8.** The arrows come from where the model says. The drawing with the read model out of the event was only an example.
- **NAV-Q9.** The flows that start with the event, those that wait for it with `when`, and the `@listener` commands.
- **NAV-Q10.** The order of `@calls` in the ZDL is the order of execution: first the calls, then the return or the errors, then the events.

How it is drawn (agent, 2026-12-29; each can be changed):

- **Open at first** (owner, 2027-01-02, now that each actor has its own lane), also in a lane that comes later. Closed, the map is the one of [NAV-R10](#nav-r10). *Commands and events* beside the title of a lane opens that one and the camera goes to it, at a size that is read; in the header, checked at first, it opens or closes all. A Spec Tour opens them only for a slide that is about one, and they are open again when it ends (*agent's detail*).
- In an open lane each form has its own column, with its command below, and then the events. What an event sets off by itself goes below it, further inside.
- The arrow to a read model comes out of the command or out of the event, as the event model says, and goes to the screen where the form leads. If no screen has it, it is at the end of the column of its command. A result whose way is drawn so is not drawn twice.
- An event from outside is below the read model that it updates. What is related to no screen is in a last lane, *By itself*.
- What is in no ZDL has its fields and no icon of a diagram. A server from before this rule has no lanes to open.

<a id="nav-r21"></a>
### NAV-R21 (proposed). Each sequence is a row that starts at the left, with its title

Owner, 2026-12-30: with all the screens in one line, nobody sees where each task starts.

- A sequence is one journey of one actor: the steps of a fence, in order. Its title is that of the journey, the heading above the fence.
- Its first screen is at the left, and its arrows stay in the row. A screen that is in several sequences has a card in each, as in a storyboard; opening any of them opens the same screen (*agent's detail*).
- A sequence is never cut into two rows.
- Below them, in the band of the actor, are its screens that are in no sequence, such as the detail that a ZDL adds ([NAV-R5](#nav-r5)).

<a id="nav-r22"></a>
### NAV-R22 (proposed). A file has its map, and `docs/project.md` has the one of the project

Owner, 2026-12-30.

| From | The button of the title bar | Also in the menu of the tab and the palette |
| --- | --- | --- |
| an event model | the map of that file alone | the map of its folder |
| `docs/project.md` | the map of the event models of its [`spec` block](project-spec.md#ps-r2), beside the button of the dossier | the same |

The map of one file is worked out with the whole folder and then cut: its actions lead to the screens of other files, which are drawn with no actions, and its findings are the same as in the whole map. Only what is of no file, such as the commands that nobody uses, is left out.

<a id="nav-r23"></a>
### NAV-R23 (proposed). A person who chooses something between two queries has two screens

`ui`, `rmo`, `ui`, with no command, because nothing changes in the system (owner, 2026-12-30):

```
tf 01 rmo Facility.listOfferedFacilities
tf 02 ui Citizen.OfferedFacilities
tf 03 rmo SlotOccupancy.getSlotAvailability
tf 04 ui Citizen.FreeSlots
```

The query in the middle is shown only on the second screen ([EM-R17](event-modeling.md#em-r17)). The first has a link to go on ([NAV-R11](#nav-r11)). Its text is the destination, and below it, small, are the query and, when a ZDL says it, what it asks for (owner, 2027-01-01):

> **→ Free slots**
> SlotOccupancy.getSlotAvailability, with facilityId, date

Two read models that go to the same `ui` are one screen with two views, such as a list with its detail beside it. No finding asks which was meant: both are right.

<a id="nav-r24"></a>
### NAV-R24 (proposed). A row of actors above the map chooses whose sequences are drawn

Owner, 2026-12-30, so that the map of a whole project does not have every lane at once.

- Each actor is a small figure with its name below and how many sequences it has. A click shows its lane below, and the map goes to it.
- One actor is shown, or all of them with *All* (owner, 2027-01-01, [NAV/26](../work/backlog.md#trial-35)). With several chosen one by one, the map went to the last one and nothing said that there were others above. At the start it is the first one.
- What is in no journey and what is *By itself* ([NAV-R20](#nav-r20)) are in the row too, each one alone: *All* is of the actors.
- Going to a card of a lane that is not shown changes to that lane.
- With only one lane there is no row.

<a id="nav-r25"></a>
### NAV-R25 (proposed). An event of a command that did not end well is told apart

Asked by the owner on 2026-12-30: event modeling is linear, and `OrderCreated` and `StockUnavailable` look as if both happened.

- **The ZDL says which one it is**: an event in a `@failure(events: …)` of the command, and in none of its `@success`. Nothing is written in the event model, and Mermaid has no colour for one frame, only for each type.
- Behind the screens ([NAV-R20](#nav-r20)) its note is red, with a dashed border and the word *Event · failure*, so it is not only a colour. An event that several commands publish is red only when it is a failure of all of them.
- As a result it is like an error ([NAV-R4](#nav-r4)): ✕, a dashed border and a dashed arrow, after the ones that end well. It leads to the screen that the event model draws after it and, without one, the person stays on the form. It does so also when the command returns something: then nothing came back.
- A screen drawn after it is an ending of its own: nobody goes on to it from the one before ([NAV-R4](#nav-r4), `next`).
- Without a ZDL both events have the neutral mark ([NAV-R15](#nav-r15)). With a ZDL without the annotation both are successes, ✓: nobody said otherwise.

```
tf 01 ui Customer.Checkout
tf 02 cmd OrdersCheckout.startOrderCheckout
tf 03 evt OrdersCheckout.OrderCreated ->> 02
tf 04 rmo OrdersCheckout.Order ->> 02
tf 05 ui Customer.OrderStatus
tf 06 evt OrdersCheckout.StockUnavailable ->> 02
tf 07 ui Customer.SoldOut ->> 06
```

The last two frames are only for a failure that has a screen of its own.

<a id="nav-r11"></a>
### NAV-R11 (proposed). A wireframe says what is there, not how it looks

A list is a table with a few of its columns and grey bars; a detail is its fields; a form is one box per datum with a hint of its type, and the mark of [NAV-R7](#nav-r7). Fields of `shown` say so and those `missing` stand out. The names of an enum are hints. There are no example values, positions, styles or images, and nothing to configure: when someone wants that, they want a design tool.

**A screen has, from top to bottom** (owner, 2027-01-01; the names are made up):

```
 LOANS OF THE DAY                             [diagram][zdl][em]
 (table of loans)
   → Opening hours                                  (link)
     Library.getOpeningHours, with what it asks for
 ─────────────────────────────────────────────────────────
 When the Loan is ACTIVE
   [■ Loan.renewLoanFor ]     in Renew for someone
      ✓ LoanRenewed → Loans of the day
      ✕ RenewalRejected
      ✕ StaffNotAllowed
   [■ Loan.returnLoan ]       in Return a book
      …
 When the Loan is OVERDUE
   [■ Loan.markLoanLost ]     in Mark a book as lost
      …
```

1. **Its views.**
2. **Links, to go on without a command:** to the screen after it in a journey ([NAV-R23](#nav-r23)) and to the detail of a list ([NAV-R5](#nav-r5)). An arrow, the destination as the main text, and the query in small. A command is a button and never a link.
3. **Its commands,** below a line, each a filled button with its name.
   - **The state is a group outside the button.** Its title names the aggregate, *When the Loan is ACTIVE*, because the state is of each loan and not of the screen. Commands without states go first, with no title. One with several is once, in a group of its own: *When the Loan is DRAFT or ACTIVE*. The groups go in the order in which their commands appear in the event models (*agent's detail*). Without an aggregate that the ZDL says, the title is *When it is ACTIVE* (*agent's detail*).
   - **All the results are below their command,** one on each line, indented, smaller and not filled: first the successes and then the failures, all in view. One that leads to a screen says which. A failure that stays on the form does not say it, because it is the usual case: `✕ RenewalRejected`, but `✕ BookUnavailable → Waiting list`.
4. **The notice** of what no ZDL says ([NAV-R15](#nav-r15)).

Each command and each link says its journey, small and as text, *in Return a book*, only when the screen joins more than one; all of them when there are several. The screen is the same whichever card opens it.

<a id="nav-r12"></a>
### NAV-R12 (proposed). The page asks and the host answers

As the page of the dossier ([DOS-R25](dossier.md#dos-r25)), with the same envelope: protocol `zenwave.navigation.webview`, version 1. A new `state` keeps the place and the zoom, and the overlay open when its card still exists; if it does not, the overlay goes to the previous one walked, and closes when none is left. `focus` marks a card and brings it into sight with the overlay closed, and shows it in the overlay when it is open. It acts when it changes, and `null` clears it, so the same card can be asked for again.

| Direction | Messages |
| --- | --- |
| host to page | `state { revision, title, graph, focus?, canOpenDiagrams? }`; `error { message }` |
| page to host | `ready`; `openSource { file, line, column }`, for a card or a finding; `openDiagram { file, kind, name }`, for the icon of a diagram ([NAV-R19](#nav-r19)) |

`file` is the ZDL, `kind` is `Command`, also for a query, or `Event`, and `name` is its exact name there, `Service.method` or the event: the elements of the links of the dossier ([DOS-R42](dossier.md#dos-r42)). The page sends `openDiagram` only with `canOpenDiagrams: true`; without it, as from a host of before or one that has no ZDL Diagrams, there is no icon. Both are additions, so the version stays 1 (*agent's details*).

## In the editor

<a id="nav-r13"></a>
### NAV-R13 (proposed). One request, `zenwave/navigationMap`

Announced in `capabilities.experimental.customRequests` ([decision 0002](../decisions/0002-server-advertises-its-requests.md)).

| | Fields |
| --- | --- |
| params | `textDocument: { uri }`, any event model of the folder, or `docs/project.md` ([NAV-R22](#nav-r22)); `only?`, for the map of that file alone; `candidates?`, the URIs of the files the client found, where the server cannot list them, as on the web |
| result | `graph` ([NAV-R9](#nav-r9)), with its files as URIs; `mermaid`; `problems: [{ file, message }]`, what could not be read, whole or in part: event models, ZDLs with syntax errors, ZFLs that name a command or an event of the map, or the folder |

The ZDLs are chosen as for the diagnostics ([EM-R6](event-modeling.md#em-r6), [EM-R12](event-modeling.md#em-r12)). Text open in the editor goes before the one on disk. The map is of the folder: when the document asked for no longer exists, or is no longer an event model, the others still give the map. It is an error of the request, `documentNotFound` or `unsupportedDocument`, only when no event model is left. Columns count characters, as in [EM-R3](event-modeling.md#em-r3), and the client turns them into its own.

<a id="nav-r14"></a>
### NAV-R14 (proposed). VS Code: *Open Navigation Map*

From the title bar of the file, the menu of its tab and the command palette, and not from the explorer or the text (owner, 2026-12-30): which map each one opens is [NAV-R22](#nav-r22). It opens beside the file, one for each map, on the screen of the cursor when there is one. It follows the changes of the event models and the ZDLs while it is open. `openSource` goes to the line. With a server that does not announce the request, the command is not offered. A folder with event models and no ZDL is enough for the extension to start: by its `*.em.yaml`, `*.em.yml`, `*.mmd` or `*.mermaid`, or by the command itself for Markdown. It works on the web too.

<a id="decisions"></a>
## Decisions to confirm

Taken by an agent on 2026-12-25 so the work could start. Each can be changed.

| | Decision |
| --- | --- |
| **NAV-Q1** which name a screen has | the one of the event model; the pages of the generator are found by what they show. Nothing is renamed ([NAV-R2](#nav-r2)) |
| **NAV-Q2** who wins, the event model or `@ui` | the event model, and the difference is a warning, not an error ([NAV-R6](#nav-r6)). **Confirmed** by the owner on 2026-12-26, with a way to correct the ZDL ([NAV-R17](#nav-r17)) |
| **NAV-Q3** does it need `@ui` | no ([NAV-R6](#nav-r6)) |
| **NAV-Q4** what moves without a command | from a list to its detail, and the order of a journey. No tabs or menus ([NAV-R4](#nav-r4), [NAV-R5](#nav-r5)) |
| **NAV-Q5** own page or part of the dossier | its own page. The dossier may put the Mermaid diagram in the document later |
| **NAV-Q6** how far the drawings go | fields, buttons and hints; no layout ([NAV-R11](#nav-r11)) |

## Not now

- The paths clicked as seeds of the verification contract ([NAV/5](../work/backlog.md#navigation-map)).
- An HTML file to send to someone, as the dossier has, or a web page of its own where one pastes an event model ([NAV-R15](#nav-r15)).
- The graph from a terminal, for agents without an editor: a thin plugin of zenwave-sdk, if it is wanted.
- Making `em.input-not-shown` tell *typed* from *missing*, as [NAV-R7](#nav-r7) does.
- What comes from the session, such as who the person is. Nothing in a ZDL says it.
