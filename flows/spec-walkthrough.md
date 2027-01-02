# Spec Tour

<a id="spec-walkthrough"></a>

**Status:** proposed; being built, local only. The rules come from the owner's answers of 2026-12-30 to the [brief](../work/spec-walkthrough-brief.md) and from the [trial](#walk-trial) of *Book a slot* of 2026-12-31; what an agent added says *agent's detail*. What a tour tells and how it sounds was decided with the owner on 2027-01-02. Work: [WALK](../work/backlog.md#walk-tasks). It was called *spec walkthrough* before, and the ids keep it.

## What it is

An interactive presentation of a spec, slide by slide, with or without a voice. A person sees first what matters most, pauses, asks their own agent about what they see, and goes on when convinced. When not, the agent writes down a doubt or a proposal.

It is to understand a spec and to validate it. The [dossier](dossier.md) and the [navigation map](navigation-map.md) already have all the content; what neither says is where to begin and what can be left for later. That is what the tour adds.

## Who owns what

| Repository | Owns |
| --- | --- |
| zenwave-sdd | the skill that writes the story and the doubts, and the one that answers the reviewer and records theirs |
| dsl-kotlin | without any LLM: the context for the authors, reading the files, checking them against the spec and joining the doubts to the story ([WALK-R13](#walk-r13)) |
| zenwave-lsp, zenwave-sdk | finding the files and giving that result: to the editors, and to an agent on the command line |
| zenwave-architectural-vistas | the player, a mode of the page of the navigation map |
| VS Code | opening a walkthrough, and the links to the sources |

## The person

<a id="walk-r1"></a>
### WALK-R1 (proposed). There are two modes, and they differ in what the person decides

| Mode | Judges | Example of a doubt |
| --- | --- | --- |
| Stakeholder | whether the business is so: screens, rules in plain words, what happens when something fails, what is left out | "Can a booking be cancelled at the last minute?" |
| Architect | whether the model holds it: commands, events, aggregates and their states, limits between services, APIs, consistency | "Does the aggregate guarantee this rule, or only the screen?" |

The tone and the order of the use cases differ too. What matters most to the business may not matter most to the architecture.

<a id="walk-r2"></a>
### WALK-R2 (proposed). The reviewer asks the questions, and the presentation never does

No slide asks for an answer, and going on is not an approval. The reviewer can pause at any moment, look at the code, the documentation or anything else, and come back to the same slide.

<a id="walk-r3"></a>
### WALK-R3 (proposed). The agent that the person already uses answers, and it does not change the spec

There is no chat of our own. A skill tells the agent to answer from the spec, naming the source, and to write only in the review file ([WALK-R9](#walk-r9)). The agent knows which slide the person is on, because the player leaves it where the agent can read it (*agent's detail*). It is the skill and the permissions of the agent that keep the spec unchanged; nothing in our tools prevents a write.

## What is shown

<a id="walk-r4"></a>
### WALK-R4 (proposed). A cover, and one short chapter for each use case

The cover tells in a few slides what the system is for, who uses it and the proposed order, with one sentence on why each use case is where it is. The use cases left for later are on the cover too, with the reason, so a wrong judgement of the agent is seen before starting. A chapter can be opened on its own, skipped or moved forward. Each mode has its own order.

<a id="walk-r5"></a>
### WALK-R5 (proposed). The agent writes a script, and our player draws it

A slide is a step of the script: the view, the element to go to, what to highlight, the narration, its summary and the signals of [WALK-R6](#walk-r6). The agent does not draw. So what is seen always comes from the models, and a mistake of the agent can only be in what it says or chooses. Paused, the map is the one of always, with its links to the sources.

The player is a mode of the page of the map: the slides are in the place of the details, and whoever touches the map pauses the tour (*agent's detail*). The views are the navigation map with its wireframes, the text of the use case, the lines of a source and the class diagram of a command. The states of an aggregate and the flow of the system come later, without changing the form of the script.

**The narration is the main text** (approved by the owner, 2027-01-02). It is complete by itself: who only listens misses nothing. The screen has its summary, one sentence and a few bullets, and says nothing that the narration does not.

- A step tells what happens, how it works and, when there is one, what it implies ([WALK-R18](#walk-r18)), as connected prose. It starts from where the last one ended. Accepted cost: a slide opened on its own may begin as a continuation.
- A step has one place on the map. If it needs another, it is two steps.
- The names of the model are seen and not heard: "the occupancy of the slot" in the narration, `SlotOccupancy` on the screen.
- Each mode has its own story, with its own steps and order: the path of the person, or the path of the request. Changing the mode goes to the beginning.
- A story is an opening ([WALK-R17](#walk-r17)) and 7 to 10 steps, 750 words at most, about five minutes. A step has 40 to 100 words, and one that only places a screen can have about 25. The minimum obliges nobody to fill in.

<a id="walk-r6"></a>
### WALK-R6 (proposed). A discreet signal says what has no support

When writing the script, the agent compares the spec with where it came from: the brief, the ADRs and the interviews that were kept. What does not match gets a short mark on its slide, which does not stop the presentation. *Example:* "No origin in the brief or the ADRs", or "Contradicts ADR 0002". The stakeholder sees the signals about the business, and the architect those about the model.

It is needed because a spec does not say what an agent supposed. *Checked 2026-12-30 in Pista Aberta by searching its documents:* no marks of it were found, and its `project.md` says that a closed question is deleted.

The script is written by an agent that did not write the spec, with a clean context (*agent's detail*).

<a id="walk-r7"></a>
### WALK-R7 (proposed). The voice is the one of the browser, and is off by default

- The narration can always be read on the screen, so nothing is lost without the voice. It is in the language of the spec.
- With the voice, a slide goes on when its narration ends. Without it, the person goes on.
- A pause stops the voice and leaves the map free. Going on returns to the slide and reads its narration from the beginning.

Approved by the owner, 2027-01-02:

- **The tour opens silent and paused,** at its first slide. Turning the voice on starts the narration from its first word.
- **Only local voices,** those that the browser marks as such, so nothing of a spec leaves the machine. Without one for the language, the tour is read.
- **The person chooses the speed and the voice,** among the local ones of the language. Both are remembered. A new speed or voice is heard from the sentence that was being read (*agent's detail:* the browser only takes it with a new speech, so each sentence is one).
- ***Read*,** beside *Voice* and always in the same place, unfolds and folds the narration. The choice stays from slide to slide, and is remembered. At first it is unfolded with the voice off and folded with the voice on.

If it does not work inside VS Code ([WALK-Q1](#walk-q1)), the walkthrough starts without a voice.

<a id="walk-r8"></a>
### WALK-R8 (proposed). With a previous version, only what changes is shown, in its context

There is a chapter only for the use cases of the iteration. Each recalls in one slide how it was, and the rest is what is new, highlighted. The other use cases are on the cover as unchanged. The walkthrough of the whole project can still be asked for, for someone new. After a revision of the spec for the doubts of a review, the next walkthrough also shows only what changed.

## The files and the cycle

<a id="walk-r9"></a>
### WALK-R9 (proposed). Each person and session has a review file, with the doubts and the proposals

It has the date, the person, the mode, the version of the spec and the chapters seen, so a review can go on another day and nobody takes for reviewed what was not opened. Each doubt or proposal names its slide and its element. The agent of the person writes it, with the skill of [WALK-R3](#walk-r3). *Example:* `reviews/2026-12-30-ana-stakeholder.md`, in the folder of the iteration.

Ideally the person has the repository cloned and may commit. If not, the skill makes a zip of the review to send, and who receives it puts it in the iteration.

<a id="walk-r10"></a>
### WALK-R10 (proposed). The script is kept in the repository, as derived material

It is in the folder `tour` of the iteration, or in `docs/tour` when it is of no iteration (*agent's detail*). The spec always wins over it, and deleting it loses no decision. It keeps the version of the spec it was made from.

The files and their format are those of [WALK-R14](#walk-r14). It names elements by their id, so a check says which steps point to something that no longer exists, and the player warns when the source of a chapter changed since. Neither can tell whether the narration is still true, so the agent writes that chapter again (*agent's detail*).

<a id="walk-r11"></a>
### WALK-R11 (proposed). Doubts lead to a revision of the spec, and what is approved is the spec

1. The spec is presented, and doubts and proposals are recorded.
2. If there are any, the spec is revised and what changed is presented. A doubt that is cleared up without a change is answered in the review file (*agent's detail*).
3. To approve is to approve the resulting spec, or the current one when there were no doubts.
4. To publish is to implement the spec and publish the software. The walkthrough and its reviews can be archived then.

<a id="walk-r12"></a>
### WALK-R12 (proposed). It is seen in VS Code, on the desktop or on the web

VS Code on the web is for whoever has nothing installed. Recording doubts is not promised there: it needs the agent of the person ([WALK-Q2](#walk-q2)). There is no HTML file to send for now. The player does not depend on VS Code to show the slides, as the page of the map does not (*agent's detail*).

## How it is made

<a id="walk-r13"></a>
### WALK-R13 (proposed). What can be deterministic is, and the LLM only tells the story and looks for doubts

To make a tour has to take much less than to implement the use case.

| Step | Who | Time in the trial |
| --- | --- | --- |
| 1. The context: the ids that can be pointed to, and only the sources of this use case with their line numbers | code | 0.1 s |
| 2. The story, for each mode | an agent | about 1 min, both at the same time |
| 3. The doubts, by another agent that does not see the story | an agent | |
| 4. To check ids, files and lines, and to put each doubt on its slide | code | 0.1 s |
| 5. To draw it | code | |

- The context has the use case, the steps of its event models, the parts of the ZDLs that its commands reach, and the brief, the scope, the ADRs and the guarantees of the project. An author reads nothing else, so it is fast, and it can only cite what it was given.
- The story and the doubts are separate because one agent that did both found fewer doubts or none ([trial](#walk-trial)).
- Any agent can be the author, and several tours of one use case can be compared. *Recommended:* one writes the story and two look for doubts, and a doubt that both found says so.

<a id="walk-r14"></a>
### WALK-R14 (proposed). A tour of a use case is three Markdown files

`01-book-a-slot.stakeholder.md`, `01-book-a-slot.architect.md` and `01-book-a-slot.doubts.md`, with the name of the file of the use case. A mode without its file is not offered. They can be read and corrected by hand.

```markdown
---
language: es
author: Sonnet 5.6
context: 3f9a0c21b7de
---
# Reservar una pista

## 1. Qué quiere la persona
- view: use-case
- highlight: 3-4
- source: brief.md#12-14

Una persona quiere jugar y busca una hora libre.

> Lo que se cuenta, completo por sí mismo y en las líneas
> que haga falta. Es lo que se lee en voz alta.
```

The three keys above are optional. `context` is the version of the context that the author was given, which code writes; another one now means that the spec changed since, and the player says so. The use case is the one of the name of the file.

| Key | In a slide |
| --- | --- |
| `at` | the id of a screen, an action, `command:`, `view:` or `event:` of the [map](navigation-map.md#nav-r9): the map goes there |
| `open: yes` | opens the wireframe of that screen or form |
| `view` | `map`, the default; `use-case`, its text with the lines of `highlight` marked; `source`, the lines of `source` |
| `diagram: yes` | the class diagram of the command, view or event of `at` |
| `source` | what supports the slide, `file#from-to` or `file`, separated by commas. The paths are from the folder of `project.md` |

A line with `! ` is a signal of [WALK-R6](#walk-r6) that the author of the story writes, and the ones with `> ` are its narration. The rest of the text is the summary that is seen ([WALK-R5](#walk-r5)). A slide without a narration reads its text aloud, so a tour of before still opens and works; its first slide is then one like the others.

A doubt has its title, its text and these keys:

| Key | In a doubt |
| --- | --- |
| `kind` | `no-origin`, a rule or a number that nothing asks for; `contradiction`, two sources that differ; `unsaid`, something that will happen and that nothing resolves |
| `for` | `stakeholder`, `architect` or `both` |
| `at`, `source` | as in a slide: where it is noticed, and the lines that show it |
| `looked` | where the answer was searched for |
| `foundBy` | who found it, when there is more than one author |

What is wrong is a problem with its file and its line, and the rest of the tour is shown: an unknown key or id, a file or lines that do not exist, a slide without a source.

<a id="walk-r15"></a>
### WALK-R15 (proposed). A doubt is shown on its slide, and all of them at the end

It goes to the slide with which it has most in common: naming its same element counts most, then being on the same screen, and citing its same lines adds to both. A slide has two at most. The one that no slide has is only in the last slide, *What is left to decide*, which code adds with all of them and a way to go to each slide.

No doubt goes to the opening ([WALK-R17](#walk-r17)): it goes to the next slide with which it has something in common, or only to the last one.

**Their titles are read aloud** (approved by the owner, 2027-01-02), after the narration of their slide and a short pause, with an entry that code adds: "A doubt here: …". A signal ([WALK-R6](#walk-r6)) has no title, so its text is read: "No support found: …". The tour does not stop, but waits a little longer before going on. The last slide says how many doubts are left and reads all the titles. So a title has no names of the model either.

*Known weakness:* a doubt can be put on a slide where it is not so clear, as "after a refusal" on the confirmation.

<a id="walk-r16"></a>
### WALK-R16 (proposed, exists in VS Code). *Create Spec Tour* gives the work to the agent of the person

Asked by the owner, 2027-01-01: who opens a project has to be able to make a tour without knowing the skill. ZenWave has no LLM of its own.

- **From where:** the [welcome page](project-spec.md#ps-r9), for the project or one use case, and the title bar of a use case or of an `iteration.md`, where it is the same button as *Open Spec Tour*. With a tour it opens it; without one it offers to create it. From a project or an iteration, the person chooses among its use cases. The tour of a whole project, with its cover, is [WALK-R4](#walk-r4), later.
- **What it does:** the code makes the context of each use case ([WALK-R13](#walk-r13)) and writes it with the instructions for the agent in `.zenwave/spec-tour/` of the repository, a folder that git ignores. Then the person chooses an agent, and a terminal opens with it and with the work asked for. So any repository can have a tour, also without the skills of zenwave-sdd.
- **The agents** are in the setting `zenwave.specTour.agents`, a name and a command for each, Claude Code and Codex by default. Only the user can change it, never a repository, because it runs a command. *Copy the prompt* serves any other agent.
- The files of the tour go where [WALK-R10](#walk-r10) says; from an iteration, to its own folder. When they are there, the editor says so and offers to open it.
- Only on the desktop ([WALK-R12](#walk-r12)): on the web there is no agent to give it to. A tour that exists opens there all the same.

<a id="walk-r17"></a>
### WALK-R17 (approved by the owner, 2027-01-02). The first slide is the opening: it says what will be told

In 80 to 120 words and in this order: what the use case is for and for whom; the central idea, the decision that the rest hangs from, which is one of design for the architect; the path, in blocks and not slide by slide; what is left out, in one sentence.

- On the screen it has the central idea in one sentence, and the blocks as bullets.
- On the map it has no place of its own: all of it is shown, with the stops of the tour marked. Code takes them from the `at` of the other slides.
- It does not mention the doubts, because the author of the story does not know them ([WALK-R13](#walk-r13)).
- The cover of the project ([WALK-R4](#walk-r4)) is another thing: it says what the system is and the order of its use cases. The opening is understood without it.

<a id="walk-r18"></a>
### WALK-R18 (approved by the owner, 2027-01-02). What a step implies is told only when the lines it cites support it

| Kind | Example | |
| --- | --- | --- |
| Written | "The same email can arrive twice, and that is accepted", in an ADR | told |
| Deduced | every booking of a slot changes the same record, so two can collide even with seats left | told, with its cause first |
| Supposed | "With many users this will be slow" | never |

- A deduction follows from the cited lines and adds no fact, such as a number, a volume or an intention. `source` has the lines that it comes from.
- If the lines give none, none is written. It is optional because an agent that has to write one makes it up. If the consequence is a gap of the spec, it is a doubt.
- **What the product is for, and why something matters to it, comes from the brief, the use case, the scope or an ADR, and never from the verification contract.** An agent wrote that one, and a sentence can be faithful to its source and still be invented: it happened in the trial by hand. If two sources differ, the story follows the brief, and the difference is a doubt.

<a id="walk-trial"></a>
## The trial, 2026-12-31

*Book a slot* of Pista Aberta, in both modes, with a throwaway player over the page of the map. Its material stays out of these repositories.

| Authors | Time | Doubts |
| --- | --- | --- |
| Sonnet, all in one | 40 s | 3 |
| GPT-6 Luna, all in one | 88 s | 0 |
| GPT-6.2 Sol, all in one, in Spanish | 136 s | 0 |
| Sonnet, story and doubts at the same time | 41 s | 6 |
| GPT-6.2 Sol, story and doubts at the same time | 62 s | 6 |

No reference was broken in any of them. Four doubts were found by both authors, and they are real: two bookings asked for at once can pass the limit of active ones; the same person can book the same slot twice; nothing says the limit of a guest without an account, nor whether the booking of a club uses the quota of the person.

## Open questions

- <a id="walk-q1"></a>**WALK-Q1.** *Partly answered:* in the browser of the owner the voice is heard; in the automated one it fails, so the player says when it does. In a webview of VS Code on the desktop (1.151, Windows, 2027-01-02) it works, with the voices of the system, all local: three in Spanish and three in English. It also says when each word is read (`boundary`). Left: VS Code on the web, and other systems. Some voices of a browser send the text to a server; those should not be used.
- <a id="walk-q2"></a>**WALK-Q2.** Which agents, if any, can be used in VS Code on the web, and can they write the review file?
- <a id="walk-q3"></a>**WALK-Q3.** Do the ids of the map stay the same when a screen or a command is renamed? If not, the check of [WALK-R10](#walk-r10) has to say it.
- <a id="walk-q4"></a>**WALK-Q4.** *Answered by the trial:* [WALK-R14](#walk-r14).
- <a id="walk-q5"></a>**WALK-Q5.** Can [WALK-R8](#walk-r8) use the comparison of the dossier ([DOS-R14](dossier.md#dos-r14), partial)? It is by element of the models, and the map has screens too.
- <a id="walk-q6"></a>**WALK-Q6.** The list of use cases of a project may already be ordered by importance, as in Pista Aberta. Does the agent start from that order, and say on the cover where it departs from it?
