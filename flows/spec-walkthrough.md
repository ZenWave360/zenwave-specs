# Spec walkthrough

<a id="spec-walkthrough"></a>

**Status:** proposed, nothing built. The rules come from the owner's answers of 2026-12-30 to the [brief](../work/spec-walkthrough-brief.md); what an agent added says *agent's detail*. One use case is tried by hand before anything is built, and the rules may change with it. Work: [WALK](../work/backlog.md#walk-tasks).

## What it is

An interactive presentation of a spec, slide by slide, with or without a voice. A person sees first what matters most, pauses, asks their own agent about what they see, and goes on when convinced. When not, the agent writes down a doubt or a proposal.

It is to understand a spec and to validate it. The [dossier](dossier.md) and the [navigation map](navigation-map.md) already have all the content; what neither says is where to begin and what can be left for later. That is what the walkthrough adds.

## Who owns what

| Repository | Owns |
| --- | --- |
| zenwave-sdd | the skill that writes the script, and the one that answers the reviewer and records their doubts |
| zenwave-architectural-vistas | the player, over the page of the navigation map |
| dsl-kotlin, zenwave-lsp | reading the script and checking it against the spec |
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

A slide is a step of the script: the view, the element to go to, what to highlight, the text, the note for the voice and the signals of [WALK-R6](#walk-r6). The agent does not draw. So what is seen always comes from the models, and a mistake of the agent can only be in what it says or chooses. Paused, the map is the one of always, with its links to the sources.

The first two views are the navigation map and the text of the use case. The states of an aggregate, the class diagram of a command and the flow of the system come later, without changing the form of the script.

<a id="walk-r6"></a>
### WALK-R6 (proposed). A discreet signal says what has no support

When writing the script, the agent compares the spec with where it came from: the brief, the ADRs and the interviews that were kept. What does not match gets a short mark on its slide, which does not stop the presentation. *Example:* "No origin in the brief or the ADRs", or "Contradicts ADR 0002". The stakeholder sees the signals about the business, and the architect those about the model.

It is needed because a spec does not say what an agent supposed. *Checked 2026-12-30 in Pista Aberta by searching its documents:* no marks of it were found, and its `project.md` says that a closed question is deleted.

The script is written by an agent that did not write the spec, with a clean context (*agent's detail*).

<a id="walk-r7"></a>
### WALK-R7 (proposed). The voice is the one of the browser, and is off by default

- The notes can always be read on the screen, so nothing is lost without the voice. They are short, and in the language of the spec.
- With the voice, a slide goes on when its note ends. Without it, the person goes on.
- A pause stops the voice and leaves the map free. Going on returns to the slide and reads its note from the beginning.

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

It is in the folder of the iteration: the cover and one file for each chapter and mode (*agent's detail*). The spec always wins over it, and deleting it loses no decision. It keeps the version of the spec it was made from.

It names elements by their id, so a check says which steps point to something that no longer exists, and the player warns when the source of a chapter changed since. Neither can tell whether the narration is still true, so the agent writes that chapter again (*agent's detail*).

<a id="walk-r11"></a>
### WALK-R11 (proposed). Doubts lead to a revision of the spec, and what is approved is the spec

1. The spec is presented, and doubts and proposals are recorded.
2. If there are any, the spec is revised and what changed is presented. A doubt that is cleared up without a change is answered in the review file (*agent's detail*).
3. To approve is to approve the resulting spec, or the current one when there were no doubts.
4. To publish is to implement the spec and publish the software. The walkthrough and its reviews can be archived then.

<a id="walk-r12"></a>
### WALK-R12 (proposed). It is seen in VS Code, on the desktop or on the web

VS Code on the web is for whoever has nothing installed. Recording doubts is not promised there: it needs the agent of the person ([WALK-Q2](#walk-q2)). There is no HTML file to send for now. The player does not depend on VS Code to show the slides, as the page of the map does not (*agent's detail*).

## Open questions

- <a id="walk-q1"></a>**WALK-Q1.** Does `speechSynthesis` work inside a webview of VS Code, on the desktop and on the web, and with which voices in Spanish? Some voices of a browser send the text to a server; those should not be used.
- <a id="walk-q2"></a>**WALK-Q2.** Which agents, if any, can be used in VS Code on the web, and can they write the review file?
- <a id="walk-q3"></a>**WALK-Q3.** Do the ids of the map stay the same when a screen or a command is renamed? If not, the check of [WALK-R10](#walk-r10) has to say it.
- <a id="walk-q4"></a>**WALK-Q4.** What is the format of the script, and where exactly are its files? To decide after the trial by hand.
- <a id="walk-q5"></a>**WALK-Q5.** Can [WALK-R8](#walk-r8) use the comparison of the dossier ([DOS-R14](dossier.md#dos-r14), partial)? It is by element of the models, and the map has screens too.
- <a id="walk-q6"></a>**WALK-Q6.** The list of use cases of a project may already be ordered by importance, as in Pista Aberta. Does the agent start from that order, and say on the cover where it departs from it?
