# Flow explorer (experimental)

<a id="flow-explorer"></a>

**Status:** experimental, written 2026-11-22 from the owner's brief of the same day. Nothing is built. On 2026-11-27 the owner decided that the explorer starts, after the walk of [FV/3](../work/backlog.md) is fixed, and accepted the agent's estimates below as the defaults ([FX-D1 to FX-D5](../work/backlog.md)); an estimate stays marked as one, and changing it is a one-line change of a switch ([FX-R3](#fx-r3)). Like [ZFL-X1 to ZFL-X4](zfl-language.md#zfl-x1) and the [state machine rules](state-machines.md), these rules may change or be rolled back, and the user docs do not describe them.

## What it is

A generic explicit-state explorer for **one instance** of a ZFL flow and the ZDLs its `systems` link. It explores control only: aggregate states, pending deliveries, timers, retries and ends. It answers, for the control part, either "no trace violates the checks" or a counterexample whose steps point at source lines. It is generic, so nobody writes one per flow.

Why this before TLA+: once ZFL-X1 to X4 exist the structural part is mechanical, and the state spaces are small (220 to 328 states in the report's runs). An explorer in process runs in the editor, needs no Java or TLC, and maps traces to lines directly. TLA+ pays off later: counters across several concurrent instances (the report's oversell), liveness with retries and timers, flows that share an aggregate, which is when a data extension ([FX-R8](#fx-r8)) exists. The agent finds; TLC proves.

## Scope

**In:** one instance; the ZFL-X view, timers and expected end states; ZDL lifecycles, transitions, `withEvents`; interleaving of deliveries and timers; checks E1 to E8; a JSON result and diagnostics with traces; the explored state graph as JSON ([FX-R11](#fx-r11)); a counterexample as a sequence diagram ([FX-R12](#fx-r12)) and replayed on the EventFlow diagram ([FX-R13](#fx-r13)); `noop` exits and state conditions ([FX-R15](#fx-r15)); the state graph drawn and navigated in VS Code ([FX-R18](#fx-r18)), agreed 2026-12-21 from the [state graph brief](../work/flow-graph-brief.md); tools for agents through the language server, with no Java ([FX-R14](#fx-r14)); the interface of a data extension.

**Out:** data (amounts, counts, field values); durations; several instances of the same flow; composition across flows (v2); TLA+ emission (v2).

## How it relates to the state machine rules

| | [FV-R4](state-machines.md#fv-r4) walk ([FV/3](../work/backlog.md)) | [FV-R5](state-machines.md#fv-r5) timers | Flow explorer |
| --- | --- | --- | --- |
| Level of [FV-D3](../work/backlog.md) | (b) | (b) | the exhaustive form of (b), and the explorer part of (c) |
| What runs | one variant at a time, in order | the timer firing before each later step of a variant, bounded | every interleaving of pending deliveries, timers and async calls, across variants |
| Finds | a command outside its `from` on the variant's path; wrong state at rest | the same, with the timer early | the same, plus races between two branches that run concurrently (report D1, D2, D11) |
| Result per | variant ([EF-R20](../flows/eventflow.md#ef-r20) title) | variant | start, with traces |

The explorer does not replace the walk: the walk names a variant and stays cheap and readable; the explorer finds what only an interleaving shows. When both find the same thing on the same line, the server shows the walk's warning ([FX-R9](#fx-r9)). A TLA+ emitter, the rest of FV-D3 (c), stays later and reuses the explored state of [FX-R4](#fx-r4).

## Who owns what

| Repository | Owns |
| --- | --- |
| dsl-kotlin | the explorer, the semantics object, the checks, the JSON result, the state graph JSON, the data extension interface (common code, JVM and JS, as [FV-R6](state-machines.md#fv-r6)) |
| dsl-views | the sequence diagram of a trace ([FX-R12](#fx-r12)) |
| zenwave-lsp | running it on open flows, publishing its findings as warnings, the requests for the result, the state graph and the trace diagram ([FX-R14](#fx-r14)) |
| vistas | highlighting a trace step on the EventFlow diagram ([FX-R13](#fx-r13)); the state graph panel of [FX-R18](#fx-r18), F, A and E in one page |
| zenwave-sdk | running it on a ZFL file from a terminal, with the `Lint` report and exit codes ([FX-R14](#fx-r14)) |
| VS Code | the trace replay controls, hosting the state graph panel of vistas ([FX-R18](#fx-r18)), and the agent tools over the server's requests ([FX-R14](#fx-r14)); [FV-R8](state-machines.md#fv-r8) and [FV-R9](state-machines.md#fv-r9) may later count explorer findings |

## How it works today

<a id="fx-t1"></a>
**FX-T1.** No explorer exists in dsl-kotlin. Checked 2026-11-22 on the local `develop` of `dsl-kotlin` (96019df, not pushed): no class named `*Explor*` or `*Walk*` under `dsl-kotlin/src/commonMain/kotlin`. The variant model of [EF-R25](../flows/eventflow.md#ef-r25) is in `eventflow/view/ZflFlowVariants.kt` and `FlowVariantTree.kt`; the ZFL-X linters are under `zfl/lint/`. FV/2 and FV/3 are being written on `feature/fv-state-machines`, not read here.

<a id="fx-t2"></a>
**FX-T2.** The prototype, written by AI agents for the formal verification report and not by the owner, is `04_explore.py` (401 lines of Python) with `repair.py`, in `ivangsa.com/src/content/articles/2026-11-12-whats-wrong-with-spec-driven-development-and-how-to-fix-it.formal-verification-findings-wild-files/`. It reads a JSON extract of the ZFL and ZDL (`model.json`), runs BFS over every interleaving for one order, and judges final states with invariants written by hand from the flow's javadoc (`04_explore.py:334-352`). It does not implement `and` joins (`:70-71`) nor `on … call` (`:195-196`). Its outputs: 220 states under the report's first reading, 274 under the owner's (`out_07_named_zfl.txt:42`, `out_07_named_zfl_caller-continues.txt:44`), 312 states and 0 bad final states for the repair of section 1.9f (`out_07_named_zfl_repaired2_caller-continues.txt:48,60`). Read 2026-11-22.

<a id="fx-t3"></a>
**FX-T3.** The Arcadia files of the report are not the files of today. The report ran on 2026-11-15/16 (report line 3); `arcadia-editions-architecture/business-flows/place-order-flow.zfl` changed after it in e1c5cab, 9e6e8de and 55b4a30 (2026-11-17), and the modulith ZDLs in 3758ff3, 158b8db, d80c596 (2026-11-17), 53687b5 and 6f314e2 (2026-11-18). Today's flow already has the repairs: `expireReservation` with `getPaymentStatus`, `OrderConfirmationRejected`, `cancelFulfillment` (`place-order-flow.experimental.zfl:275-292, 155-171, 306-315`). The flow the report read is `place-order-flow.zfl` at 915d073 (2026-10-14). Checked with `git log` 2026-11-22.

<a id="fx-t4"></a>
**FX-T4.** No example flow uses an `and` join or `async call`. Checked 2026-11-22 over every `.zfl` under `arcadia-editions` and `pista-aberta`. They appear only in dsl-kotlin test fixtures (`commonTest/resources/flow/editing-fixtures.zfl:89,185,191`, `subscriptions.zfl:70`) and in the user guide (`ZFL-Flow-Language.mdx:257, 609`).

<a id="fx-t5"></a>
**FX-T5.** The analyser already says two things about `async call`: an `on` after one is an error, "Async calls do not receive responses" (`zfl/semantic/ZflSemanticAnalyzer.kt:504-509`); async-calling a command that declares only `response` outcomes is a warning, "Async responses are not published events" (`:751-756`). An `on … call Y` makes the following `on` lines handle `Y`'s responses (`:534-536`), and a chain ends the command only when every response of `Y` is handled by an exit (`:697-704`). Read on local `develop` 2026-11-22.

<a id="fx-t6"></a>
**FX-T6.** The six Pista Aberta flows (`pista-aberta/architecture/business-flows/*.zfl`) have no `view` and no ZFL-X `timer`; their timed starts are free `@time` text such as `"24 hours before the slot starts and Booking is CONFIRMED"` (`booking-lifecycle-flow.zfl:42`). Their ZDLs have 28 `@lifecycle`/`@transition` annotations in four files. Checked 2026-11-22.

## Rules

<a id="fx-r1"></a>
### FX-R1 (experimental). The explorer explores the control of one instance and gives one of three answers

For one start of a flow, the explorer runs every order in which the flow's steps can happen for a single instance, and answers *ok* (no trace fails a check), *violations* (each with a trace), or *incomplete* (the state cap was hit, or the flow uses a construct this version does not explore). *incomplete* is never reported as *ok*. *Example:* Arcadia from `StartOrderCheckout` answers *violations*, with a trace where the order ends CANCELLED and the payment CAPTURED (report D1), on the report's revision ([FX-T3](#fx-t3)).

<a id="fx-r2"></a>
### FX-R2 (experimental). It reads the resolved ZFL and ZDL models, never the text again

The caller supplies the parsed ZFL and, for each system, the resolved ZDL, as for the cross-file linter of [ZFL-X4](zfl-language.md#zfl-x4). From the ZFL it reads `view … by` ([ZFL-X1](zfl-language.md#zfl-x1)), `start`, `when` (with `and` groups), `do`, `call`, `async call`, `on`, `emits`, `response`, `emits response`, `@outcome`, `timer after|at … unless` ([ZFL-X2](zfl-language.md#zfl-x2)), `end` with expected states ([ZFL-X3](zfl-language.md#zfl-x3)) and `@rules` ([ZFL-R12](zfl-language.md#zfl-r12)). From each view member's ZDL it reads `@lifecycle(field, initial)` and the enum of that field, every `@transition` row of a method, `withEvents` with its `[A | B]` alternatives (`Zdl.g4:278-281`), `@listener` and `@timer`. It reuses the variant and step model of [EF-R25](../flows/eventflow.md#ef-r25) for the order of lines inside a command. *Example:* `@transition(to: AUTHORIZATION_REQUESTED)` and `@transition(from: AUTHORIZATION_REQUESTED, to: [AUTHORIZED, DECLINED, FAILED])` on `authorizePayment` (`payments-processing-domain-model.zdl:126-127`) are two rows of one method, both read.

<a id="fx-r3"></a>
### FX-R3 (experimental). The semantics is an object of named switches, and the result prints the switches it ran with

Every point where the languages do not say what happens is a switch with a name and a default, in one `Semantics` object; the JSON result and the first line of every diagnostic's trace carry the switches that differ from the defaults. A switch whose default rests on an estimate links to the question; changing the default when the owner answers is a one-line change and moves the checks listed under that question. *Example:* running Arcadia with `delivery = atLeastOnce` prints `semantics: delivery=atLeastOnce` and may add findings where a second delivery creates a second Order.

| id | Switch | Default | Other values | Rests on |
| --- | --- | --- | --- | --- |
| <a id="fx-s1"></a>FX-S1 | `atomicCommand` | `true`: a command and every `call` inside it are one atomic step | — | user guide, `call` is "inline, same transaction" (`ZFL-Flow-Language.mdx:272`); [FX-G4](#fx-g4) |
| | `onExit` | an `on` that answers with `response`, `emits` or `emits response` ends the command; an unhandled response goes on | — | [ZFL-R1](zfl-language.md#zfl-r1) |
| | `chainedCall` | `sameStepThenContinue` | `sameStepExit` | estimate [FX-C1](#fx-c1), answers [FX-C2](#fx-c2), [FX-C3](#fx-c3) |
| | `chainedUnhandled` | `continue` | `propagate` | estimate [FX-C4](#fx-c4) |
| | `callDepth` | `8` | any number | estimate [FX-C5](#fx-c5) |
| <a id="fx-s2"></a>FX-S2 | `delivery` | `exactlyOnce`: an event is delivered once to each `when` that names it, in any order | `atLeastOnce`: plus one duplicate per event | estimate [FX-G6](#fx-g6) |
| <a id="fx-s3"></a>FX-S3 | `asyncCall` | `ownStep`: the callee runs later as its own step, interleaved like a delivery | — | estimate [FX-B1](#fx-b1) |
| | `afterAsyncCall` | `unreachable`: lines after it do not run, and are reported | `sameStep` | estimate [FX-B2](#fx-b2) |
| <a id="fx-s4"></a>FX-S4 | `emitsWithoutOutcome` | `alternatives` | `together` | estimate [FX-G1](#fx-g1) |
| | `outcomeLines` | lines with different `@outcome` are alternatives; events on one line are emitted together | — | user guide (`ZFL-Flow-Language.mdx:178-179`) |
| <a id="fx-s5"></a>FX-S5 | `targetState` | `rowThenName`: the `@transition` row whose `from` holds the current state and whose `to` names a state the event matches; else the state the event names (`PaymentCaptureFailed` → `CAPTURE_FAILED`), reported as an assumption | `rowOnly` | brief; report 1.3 (21 of 24 by name) |
| | `rowChaining` | `alternatives`: each call takes one row, the one whose `from` holds the current state | `steps`: if its `to` is the `from` of another row of the same method, that row runs in a later step; `chained`: both in one step | owner 2026-12-23, [FX-G9](#fx-g9) |
| <a id="fx-s6"></a>FX-S6 | `outsideFrom` | `silent`: no state change, no event, finding E5, marked assumed | — | owner 2026-11-16 (report 1.9, line 234); [FX-G2](#fx-g2) |
| | `outsideFromSyntax` | `outcomes`: a `@failure` without `to` is the declaration ([CO-R10](command-outcomes.md#co-r10)) | `none`, `transitionRowWithoutTo` (not built: they make the start incomplete) | [FX-G2](#fx-g2), answered by CO-R10 |
| <a id="fx-s7"></a>FX-S7 | `createWhenExists` | `silent` for a single member; a new instance for a `[]` member | `overwrite` | estimate [FX-G3](#fx-g3) |
| <a id="fx-s8"></a>FX-S8 | `timers` | [ZFL-X2](zfl-language.md#zfl-x2): armed by the `after` event, disarmed atomically by any `unless` event, may fire at any moment while armed, at most once | — | owner, [FV-D5](../work/backlog.md) |
| | `unlessRace` | `false`: the `unless` event disarms the timer atomically; a disarmed timer never fires and is not pending, as if it had run a `noop` | `true`: an armed timer may still fire once after one of its `unless` events, as a scheduler's cancellation can lose the race; the flow's `noop` conditions must cover it ([FX-R16](#fx-r16)) | owner 2026-12-22, [FX-D15](../work/backlog.md); `true` was the agent's default, kept as an option |
| | `atTimerArming` | `onCreate`: armed once the member holding the field exists; never re-armed | — | estimate [FX-G7](#fx-g7) |
| | `legacyTime` | `afterPattern`: a `start` with `@time("… after E [and not A or B …]")` is read as a timer; other texts are plain starts | `off` | estimate [FX-G12](#fx-g12) |
| <a id="fx-s9"></a>FX-S9 | `retryBound` | `2` executions per command inside one cycle of the policy graph; past it, only outcomes that leave the cycle | any number | brief |
| <a id="fx-s10"></a>FX-S10 | `joinOrdered` | `false` | `true` | estimate [FX-A2](#fx-a2) |
| | `joinFires` | `oncePerInstance` | `perPair` | estimate [FX-A3](#fx-a3) |
| | `joinEventAlsoSingle` | `true` | `false` | estimate [FX-A4](#fx-a4) |
| | `halfJoinAtRest` | `stuckIfNoEnd` | `alwaysWarn`, `valid` | estimate [FX-A5](#fx-a5) |
| <a id="fx-s11"></a>FX-S11 | `initialMembers` | `noneIfCreatedElseInitial` | `allNone`, `everyState` | estimate [FX-G10](#fx-g10) |
| <a id="fx-s12"></a>FX-S12 | `implicitView` | `serviceAggregates`: without a `view`, every aggregate a command's service names is one member | `off` (no view: *incomplete*) | estimate [FX-G11](#fx-g11) |
| <a id="fx-s13"></a>FX-S13 | `arrayMembers` | a `[]` member is a multiset of instance states; a command applies to every instance in one of its `from` states | — | owner [FV-D5](../work/backlog.md) (every instance); estimate [FX-G8](#fx-g8) |
| <a id="fx-s14"></a>FX-S14 | `outsideFlowCommands` | `ignored` | — | default taken in [FV-D5](../work/backlog.md) |
| <a id="fx-s15"></a>FX-S15 | `stateCap` | `100000` | any number | brief |
| <a id="fx-s17"></a>FX-S17 | `crossContextRead` | `atomic`: a `call … returns M` of another bounded context reads M in the same step as the rest of the command ([FX-G4](#fx-g4)) | `stale`: the read is a step of its own, kept as a snapshot; the rest of the command runs in a later step on that snapshot, so other steps can change M in between | owner 2026-12-21, [FX-D13](../work/backlog.md) |
| <a id="fx-s16"></a>FX-S16 | `ruleChoice` | `perTrace`: an `on rules(x)` condition is chosen once per trace, held or not, and keeps that choice for the rest of it | `perStep` | owner 2026-12-21, [FX-D9](../work/backlog.md) |

<a id="fx-r4"></a>
### FX-R4 (experimental). The explored state is the control of one instance, and hashes canonically

A state is: the state of each view member (`none` when it does not exist; a sorted multiset for a `[]` member); the multiset of pending deliveries, as pairs of event and consuming `when`; pending `async call`s; the timers armed; the events seen (for joins and ends); the ends reached; the retry counters. Two states that differ only in the order of a multiset are the same state. Nothing else is in it: no field values, no clock. *Example:* after `startOrderCheckout` emits `OrderCreated`, the state is `Order=CREATED, StockReservation=[RESERVED]`, pending `{(OrderCreated, authorizePayment)}`, timer `expireReservation` armed, ends `{}`.

<a id="fx-r5"></a>
### FX-R5 (experimental). Breadth first from each start, with a cap and a stable order

The explorer runs breadth first from each `start` separately, keeping a predecessor link per state so that every finding has a shortest trace. A step is: deliver one pending event to one consumer, run one pending async call, or fire one armed timer. Successors are generated in a stable order (consumer by source line, then event name), so the same input gives the same states, the same traces and the same output, byte for byte. Reaching `stateCap` ([FX-S15](#fx-s15)) stops that start with *incomplete*. *Example:* Arcadia under the defaults has a few hundred states per start (the prototype found 220 to 328, [FX-T2](#fx-t2)); a flow that hits 100000 is reported *incomplete* with the count, not *ok*.

<a id="fx-r6"></a>
### FX-R6 (experimental). Eight checks, evaluated at rest, all warnings

A state is *at rest* when no action is enabled: no pending delivery, no pending async call, no armed timer. Checks are evaluated in states at rest, except E5, E7 and E8, which are evaluated on the step where they happen. Every finding is a warning, as for [ZFL-X4](zfl-language.md#zfl-x4), anchored on the line named below.

| id | Finds | Anchored on |
| --- | --- | --- |
| <a id="fx-e1"></a>E1 | at rest, no `end` reached (stuck) | the last step of the trace |
| <a id="fx-e2"></a>E2 | more than one `end` outcome reached | the second `end` line reached |
| <a id="fx-e3"></a>E3 | at rest, a member's state is not one the reached `end` expects ([ZFL-X3](zfl-language.md#zfl-x3), `none` included) | the `end` line |
| <a id="fx-e4"></a>E4 | a cycle from which no state at rest can be reached | the commands of the cycle |
| <a id="fx-e5"></a>E5 | a command reached while its member is outside every `from` of its rows, and nothing declares what it does there ([FX-S6](#fx-s6)) | the `when` or `call` line |
| <a id="fx-e6"></a>E6 | never reached in any trace: a lifecycle state, a `@transition` row, an `end` outcome, a `do` block, a timer, an `on` line, a line after `async call` | the element |
| <a id="fx-e7"></a>E7 | a `call` handles or receives a response the callee does not declare; an emitted event with no consumer that is not an end | the `on` or `emits` line |
| <a id="fx-e8"></a>E8 | an event triggers a command with a `from` on a member that does not exist yet | the `when` line |

E3 is evaluated at rest, not when the end event is emitted; otherwise report D1, where the cancellation finishes after the charge, goes unseen. E2 relies on end outcomes being exclusive, as `04_explore.py:340` assumed. *Example:* on the report's revision, the trace of D1 ends at rest with `orderCancelled` reached and `Payment=CAPTURED`, which is E3 on the `orderCancelled` line; the same trace also reaches `completed`, which is E2.

The loop warning of [FX-S9](#fx-s9) is an information, not a check: "retryPayment → reauthorizePayment loops with no bound in the model; explored up to 2". It is given once per cycle, since neither language can state a bound.

<a id="fx-r7"></a>
### FX-R7 (experimental). The result is JSON, and every finding carries a trace

The result has a summary per start (result, states, transitions, states at rest, good and bad states at rest, the semantics used) and a list of findings. Each finding has its check id, its message, its source range and a trace. Each trace step gives the command (or the timer), its source line, the events emitted and the state diff. A step of `kind` `continuation` is the next row of a command whose rows chain ([FX-G9](#fx-g9); only with `rowChaining=steps`), with that command; a state of the graph lists the commands with a row still to run in `continuations`. Assumptions the run made (`namedByEvent`: a state no row names, taken because the run's events name it ([FX-S5](#fx-s5)); a silent command outside `from`; an outcome chosen without data) are listed on the step that made them; a single row `to` the events do not name is kept with no note. Each trace step also carries the id of the state it reaches in the state graph ([FX-R11](#fx-r11)), and the ids of the EventFlow nodes and edges it crosses, which [FX-R13](#fx-r13) highlights.

*Example:*

```json
{
  "flow": "PlaceOrderFlow", "start": "StartOrderCheckout", "result": "violations",
  "semantics": { "delivery": "exactlyOnce", "emitsWithoutOutcome": "alternatives" },
  "summary": { "states": 274, "transitions": 442, "atRest": 29, "good": 5, "bad": 3 },
  "findings": [{
    "check": "E3", "message": "orderCancelled reached with Payment CAPTURED; expected [VOIDED, ...]",
    "range": { "line": 351 },
    "trace": [
      { "command": "startOrderCheckout", "line": 100, "emits": ["OrderCreated"], "diff": { "Order": "none→CREATED" } },
      { "timer": "expireReservation", "line": 292, "emits": ["StockReleased"], "assumed": ["NoPaymentResult chosen without data"] }
    ]
  }]
}
```

The numbers are the prototype's ([FX-T2](#fx-t2)), not a prediction: findings are compared, not counts ([FX-AC1](#fx-ac1)).

<a id="fx-r8"></a>
### FX-R8 (experimental). A data extension has an interface in v1 and no implementation

`DataExtension` has four parts: `init` (the data state of a new instance), `guard(command)` (whether the command acts, given the data), `effect(command, outcome)` (how the data changes), and `invariants` (predicates over control and data, checked in every state). There is at most one per flow, keyed by a hash of the text of the `rules` blocks ([ZFL-R11](zfl-language.md#zfl-r11)) it is derived from; when the hash no longer matches, the extension is ignored and the run says so. v1 ships the interface and runs without one. Data effects come from rule text and javadoc through this extension, written later by an agent; a `modifies` clause in the grammar is not planned. A TLA+ emitter would reuse the same state ([FX-R4](#fx-r4)) plus the extension. *Example:* an extension for the report's oversell keeps `available` per product, guards `reserveStock` on `available > 0`, and states the invariant `available >= 0`; with two concurrent instances that is TLA+ work, not this explorer's.

<a id="fx-r9"></a>
### FX-R9 (experimental). The checks live in dsl-kotlin, the server shows them next to the walk

The explorer is in `dsl-kotlin`, common code, beside the walk ([FV-R6](state-machines.md#fv-r6), [FV-D7](../work/backlog.md)). The server runs it on open flows as it runs the walk ([FV-R1](state-machines.md#fv-r1), [FV-R2](state-machines.md#fv-r2), [FV-D4](../work/backlog.md): diagnostics always), publishes its findings as warnings on the ZFL with the trace as related information, and does not repeat a finding the walk already reports on the same line for the same member. An *incomplete* run is one information on the `flow` line. A request returns the JSON of [FX-R7](#fx-r7). Each flow must explore in under one second, so it can run while editing. *Example:* editing `place-order-flow.experimental.zfl` refreshes the walk's warnings and the explorer's; an E3 the explorer finds is a warning on its `end` line, and hovering it lists the trace, one step per line.

<a id="fx-r10"></a>
### FX-R10 (experimental). A construct the explorer does not explore makes the result incomplete, not ok

For any construct this version cannot explore (a `timer at` on a field of a member with no lifecycle, a flow with neither a view nor services when `implicitView` is `off`), the start that reaches it answers *incomplete* and names the construct and its line. `and` joins and `async call` are explored since [FX/4](../work/backlog.md) (dsl-kotlin `195dd84`). *Example:* a flow with `timer at Notification.orderId` where Notification has no lifecycle answers *incomplete: timer at a member with no lifecycle*, with its line.

<a id="fx-r11"></a>
### FX-R11 (experimental). The explored state graph can be asked for, as JSON

For one start, the explorer can return the graph it explored. A node is a state ([FX-R4](#fx-r4)): its id, each member's state, the pending deliveries, the armed timers, the ends reached, and whether it is at rest and good or bad. An edge is a step ([FX-R5](#fx-r5)): its kind (delivery, async call, timer), the command or timer, its source line, the events it emits, and the assumptions it made. Ids are stable: the same input gives the same ids, from the canonical order of [FX-R5](#fx-r5), so a debugging session or a later view can refer to a state across runs of an unchanged flow. The graph is cut at `stateCap`, and says so. It is for debugging and is the input of the state graph view ([FX-R18](#fx-r18)). *Example:* Arcadia from `StartOrderCheckout` gives a few hundred nodes; the node a D1 trace ends in is at rest and bad, and its id is the last state id of that trace ([FX-R7](#fx-r7)).

<a id="fx-r12"></a>
### FX-R12 (experimental). A counterexample is shown as a sequence diagram

`dsl-views` turns one trace of [FX-R7](#fx-r7) into a Mermaid `sequenceDiagram`, with the same participants as the flow's sequence diagrams ([EF-R20](../flows/eventflow.md#ef-r20)): each step is the command or timer with the events it emits, a note gives the state change, and the step that breaks the check is marked with the check id. The server returns it for a finding, and the ZFL preview shows it from the finding's hover or code action. *Example:* the D1 trace reads `startOrderCheckout → authorizePayment → expireReservation (timer) → … → cancelOrder`, with a note `Payment: AUTHORIZED→CAPTURED` and `E3 at orderCancelled` on the last step.

<a id="fx-r13"></a>
### FX-R13 (experimental). A counterexample can be replayed step by step on the EventFlow diagram

From a finding, VS Code opens the flow's EventFlow diagram (the full diagram, not a variant) and highlights the nodes and edges of the current step of the trace, dimming the rest; next and previous move through the steps, and a step shows its state change and assumptions beside the diagram. vistas highlights a given list of node and edge ids; it does not compute the trace. *Example:* stepping through D1 lights `authorizePayment`, then the `expireReservation` timer, then `cancelOrder`, and the last step shows `E3: Payment CAPTURED, expected VOIDED`.

<a id="fx-r14"></a>
### FX-R14 (experimental). In the editor the explorer runs in the language server; outside it, in the `Lint` of zenwave-sdk

In the editor the explorer runs where the server runs, on Node and in the browser, so it needs no Java. The server has requests for the result ([FX-R7](#fx-r7)), the state graph ([FX-R11](#fx-r11)) and a trace's sequence diagram ([FX-R12](#fx-r12)), each with the semantics switches as optional parameters ([FX-R3](#fx-r3)), so a caller can ask "and with `delivery = atLeastOnce`?". VS Code offers them to agents in the editor as language model tools (`contributes.languageModelTools`, `vscode.lm.registerTool`): explore a flow, get the state graph, explain a finding. Outside the editor, agents and CI run `jbang zw -p Lint zflFile=<file.zfl>`: the ZFL linters, then the explorer, whose findings are warnings with their trace and, in the JSON report, the sequence diagram of [FX-R12](#fx-r12). The language server has no command line ([FX-D18](../work/backlog.md)). *Example:* an agent in VS Code asked to "check the place order flow" calls the explore tool, reads the D1 trace, proposes an `unless` on the timer, edits the flow and calls the tool again to see the finding gone.

<a id="fx-r15"></a>
### FX-R15 (experimental). A `noop` is a step that changes nothing, and declared conditions are evaluated, not guessed

The explorer reads [ZFL-X5 to ZFL-X7](zfl-language.md#zfl-x5). When a step reaches `on <condition> noop`, the step consumes its delivery or its timer, changes no member and emits nothing, and carries `noop` with its reason on the edge and the trace step. A state condition is evaluated on the state at that point of the step. `call X returns M` reads M's state in the same atomic step ([FX-G4](#fx-g4)), or, with `crossContextRead=stale` ([FX-S17](#fx-s17)) for a member of another bounded context, in a step of its own whose snapshot the rest of the command decides on; the explorer invents no response for it. `any` holds when at least one instance of a `[]` member holds the value. A declared failure of the call is another branch, without the state read. Which answers of a call are successes and which are failures is what [ZFL-X8](zfl-language.md#zfl-x8) says, for declared and qualified calls alike: both forms of the same call have the same paths. `on rules(x)` is a choice: both branches are explored, the branch is listed in `assumed` (`rules(minimumAmount) holds`), and with `ruleChoice=perTrace` ([FX-S16](#fx-s16)) the same rule keeps its branch for the rest of the trace; a data extension that gives the rule a predicate replaces the choice ([FX-R8](#fx-r8)). Checks: E5 is a command outside every `from` that no `noop` condition covers; E6 adds a `noop` no trace reaches, and a command whose `noop` conditions hold in every state it is reached in; a finding whose trace depends only on assumed rule branches says so in its message. *Example:* Arcadia's expiry with `call getPayment returns Payment` and `on { Payment: not none } noop("payment owns the end")` no longer releases the stock while a payment is in flight, so the E1 at `confirmOrder` (line 178), the E1 at `releaseStock` (line 284) and the E3 at `orderCancelled` (line 361) of 2026-12-21 are not found ([FX-AC7](#fx-ac7)).

<a id="fx-r16"></a>
### FX-R16 (experimental). An `unless` is an optimisation; the `noop` is the guarantee

By default an `unless` event disarms the timer, and the implementation of the scheduler is expected to handle the race. With `unlessRace=true` ([FX-S8](#fx-s8)), a check the owner keeps as an option (2026-12-22), an `unless` event marks the timer as cancelled but leaves one more firing possible, as a scheduler's cancel can come after the job started. The firing runs the timer's body, whose `noop` conditions decide. A timer that, under the race, reaches a state its conditions do not cover is found like any other step (E3, E5). *Example:* `timer after OrderCreated "10 minutes" unless PaymentDeclined do expireReservation` with no `noop` on Payment gives a trace where `PaymentDeclined` arrives, `releaseStock` releases the stock, and the timer still fires on a reservation that is no longer RESERVED: E5, unless a `noop` or a declared rejection ([CO-R10](command-outcomes.md#co-r10)) covers it.

*Decided by the owner, 2026-12-22 ([FX-D15](../work/backlog.md)):*
- A callee outside its `from`, or rejected, returns nothing (`none` for a `returns`) and emits nothing. The caller keeps its own state change and goes on; a flow that must not go on asks with `call … returns M` and an `on { M: … }` condition.
- A `noop` undoes the step's changes inside the bounded context of the command, calls to its own bounded context included (one transaction). A call to another bounded context already made is not undone: undoing it needs an event and a compensation, which the flow writes.
- An `async call` runs as its own step ([FX-S3](#fx-s3)), like an event listened to within the flow. A command with no `do` in the flow takes its effect from its ZDL `@transition` rows, for `call` and `async call` alike ([ZFL-X8](zfl-language.md#zfl-x8)).
- A state condition on a member with no `@lifecycle` is explored both ways, as an assumption on the step, like `on rules(x)`; the linter warns that the member has no states. The start is not *incomplete* for it.
- The lifecycle walk of [FV-R4](state-machines.md#fv-r4) honours `noop` exits and state conditions as the explorer does.

*Decided by the owner, 2026-12-22 ([FX-D16](../work/backlog.md)):*
- `call X returns M`, when X ends in a `noop`, brings M as it is, not `none`: a `noop` means "I do nothing", not "M does not exist". *Example:* with `do getReservation { noop }` and a Reservation RESERVED, `on { Reservation: none } emits Failed` does not fire.
- With `unlessRace=true`, a state whose only work left is the late firing of a cancelled timer is at rest: the checks at rest run there, and again where the flow rests after that firing.
- With `crossContextRead=stale`, an event that a call to the command's own context emitted before the read stays emitted when a later `noop` undoes that call's change. It is a known limit of that option; the default has no such case.
- While a `noop` may still undo a finished call to the command's own context, that call's events wait until the command ends. They are emitted if the change stays, and never if it is undone. This is the exception to "each command emits at its own last row" ([FX-G9](#fx-g9)).

<a id="fx-r17"></a>
### FX-R17 (experimental). The state graph tells every state and step apart

Every edge of the state graph ([FX-R11](#fx-r11)) carries what a trace step carries ([FX-R7](#fx-r7)): `diff`, `flowNodes`, `flowEdges`, and `noop` when it is one. Every node carries all of its state ([FX-R4](#fx-r4)), so two nodes never look the same in the JSON: besides members, pending deliveries, continuations, armed timers and ends, the timers spent (fired or cancelled), the retry counters, and for a continuation the outcome already chosen. *Why:* on 2026-12-21 Arcadia gave 694 nodes of which only 234 differed in the JSON (`s3` and `s4` after `authorizePayment` looked the same, the chosen outcome being hidden), so a view could not explain them.

<a id="fx-r18"></a>
### FX-R18 (experimental). VS Code draws the state graph, with three synchronised areas

A panel built in vistas as a package of its own beside the EventFlow (owner 2026-12-22), hosted by VS Code in a webview, opened from a finding (at its last state, with its trace loaded) or from a command on a flow and start, which the ZenWave menu of a ZFL and the palette offer in the editor's group and to the side, as they do for the EventFlow diagram (owner 2026-12-23), shows ([mockup](https://claude.ai/artifact/MgocNCWRupjjhpNUoyR9jS), accepted by the owner 2026-12-21):
- **F, the graph by member tuple.** One node per distinct tuple of view member states, in layers from the start; edges that change no member fold into their node as a count; borders mark good and bad states at rest; the tuples of the current trace and the current step are filled. A click loads the shortest trace to the first state of that tuple; the panel lists the concrete states of the tuple, and a click on one loads its trace.
- **A, the timeline.** One row per step of the current trace, one column per view member; a cell shows the member's state, marked with its previous state when the step changed it; the step's command or timer, trigger, line, emitted events, `noop` reason and assumptions. First, previous, play and pause, next, last; a click on a row moves there.
- **Manual simulation.** The steps enabled at the current state, with their member changes and events; choosing one cuts the trace there and follows it.
- **State detail.** Everything that tells the state apart ([FX-R17](#fx-r17)): members, pending deliveries with their line, armed, spent and cancelled timers, continuations, retries, chosen outcomes, joins, rules, ends, verdict. Two different states never show the same detail.
- **Findings**, each with its message ([FX-R19](#fx-r19)); a click loads its trace. A finding with a trace links to its replay and its sequence diagram; one without (E6) opens with its text only.
- **E, the EventFlow diagram** in the same page, with the current step lit, as the replay of [FX-R13](#fx-r13) does with vistas; F, A and E are kept in step inside the page, with no messages between panels. vistas draws a `noop` exit as Mermaid does, a dashed exit labelled `noop: reason`, and labels a call's edge with the member it `returns` (owner 2026-12-21).

VS Code asks the server for the whole graph of one start (`zenwave/flowStateGraph`) and the flow's EventFlow view, and passes them to the page, which groups tuples itself; it works on the desktop and on the web. A step opens its source line; a line that belongs to a ZDL (an E6 state) names its system, and VS Code opens that system's ZDL as the server resolved it, or says it could not.

When the flow or a ZDL it uses is edited, a visible panel is drawn again once per pause, and a hidden one when it is shown. It stays on the finding and step, or the state, that the user was looking at when they still exist; when they do not, or when the user's own simulation steps are lost, the page says so. A click made on a graph that has been replaced opens nothing. The messages between the page and its host (`zenwave.stategraph.webview`, version 1) are documented in the README of `@zenwave360/vistas-stategraph-webview`.

The view is how the owner checks the explorer: no separate catalogue is planned ([FX-D11](../work/backlog.md)).

<a id="fx-r19"></a>
### FX-R19 (experimental). A finding's message tells what happens, how, and where

dsl-kotlin writes each finding's text, the same for every client: **what happens**, in plain words (`the order ends CANCELLED while the Payment is AUTHORIZED`); **how it gets there**, the commands and timers of its trace in one line, without the start step; **what was expected**, the `end` line or the `from` of the row. The JSON keeps `message` and adds `story: { what, how, expected }`. A `noop` reason and an assumed rule branch appear in it when the trace takes them. The diagnostic shows `what`, its related information the rest, and its code actions open the panel ([FX-R18](#fx-r18)), the replay and the sequence diagram.

## Acceptance

<a id="fx-ac1"></a>
**FX-AC1. Arcadia, the report's revision.** `place-order-flow.zfl` at 915d073 against the modulith ZDLs before 3758ff3 ([FX-T3](#fx-t3)) gives findings matching D1, D2, D3 and D11 of the report. Compared by finding, not by state count: the semantics differs from the prototype's. D11 (an order confirmed with its reservation released) is a property of a step, not of a state at rest; it counts as reproduced when its trace ends at rest in a state that E3 rejects, and the acceptance says so if it does not. Not checked: that 915d073 parses with today's grammar.

<a id="fx-ac2"></a>
**FX-AC2. Arcadia, the repair.** The repair of report section 1.9f (`repair.py`, `apply_repair` and `apply_repair2`) applied to the same revision gives 0 bad states at rest.

<a id="fx-ac3"></a>
**FX-AC3. Arcadia, today.** `place-order-flow.experimental.zfl` and `place-order-flow.zfl` against today's modulith ZDLs run, and each finding is triaged by hand. They already carry the repairs ([FX-T3](#fx-t3)), so D1 to D11 are not expected. Known noise: `getPaymentStatus` answers from data the explorer does not have, so both responses are explored (`place-order-flow.experimental.zfl:288-292`), and `StockReservationConfirmed` has no consumer on purpose (`:173-181`), which is E7.

<a id="fx-ac4"></a>
**FX-AC4. Pista Aberta.** The six flows of `pista-aberta/architecture/business-flows/` against `architecture/models/*.zdl` run without crashing, using `implicitView` ([FX-T6](#fx-t6)), and each finding is triaged by hand.

<a id="fx-ac5"></a>
**FX-AC5. Mutations.** On the experimental Arcadia flow with a `timer … unless` added: removing one `unless` event gives a new finding; removing an `end` outcome gives E1; removing a `@transition` row gives E5 or E6.

<a id="fx-ac6"></a>
**FX-AC6. Time.** Each flow above explores in under one second on the JVM and on Node.

<a id="fx-ac7"></a>
**FX-AC7. Arcadia with `noop`.** `place-order-flow.experimental.zfl` migrated to ZFL-X5 and X6 (`call getPayment returns Payment`, `on { Payment: not none } noop`, `on { StockReservation: not RESERVED } noop`, `on { Fulfillment: none } noop` on `cancelFulfillment`) against the modulith ZDLs with `getPayment(...) Payment?`: no E1 and no E3 from `StartOrderCheckout`, no E8 on `cancelFulfillment`; the remaining findings are triaged by hand.

<a id="fx-ac8"></a>
**FX-AC8. The view.** From the E3 of [FX-AC1](#fx-ac1) or any finding of FX-AC7, the panel opens at its bad state; play steps through the trace with the member changes of every step; manual simulation from `s0` reaches that bad state by choosing steps; no two nodes of the graph look the same.

## Open questions

The brief's questions, A1 to G8, with their letters kept and the prefix `FX-`. G9 to G12 were added by the agent writing this document. **The owner has answered none of them.** Each gives the agent's estimate, or the document that already answers it. [FX/1](../work/backlog.md) asks the owner to confirm them.

### `and` joins

<a id="fx-a1"></a>
**FX-A1.** Is the join correlated by the `view` key? Is a `view` required to use `and`?
- Estimate (not decided by the owner): correlated by the instance, which in a one-instance exploration is implicit, and a `view` is not required.
- Why: [ZFL-X1](zfl-language.md#zfl-x1) correlates events by the view key; the explorer has one instance by construction ([FX-R1](#fx-r1)); `and` predates `view` in the grammar (`Zfl.g4:189`) and in the user guide (`ZFL-Flow-Language.mdx:609`).
- Switch: none in v1; correlation becomes a switch with several instances (v2).
- What changes if wrong: if a view is required, a flow with `and` and no view gets a new finding; no check changes in one-instance runs.

<a id="fx-a2"></a>
**FX-A2.** Does order count (B before A)?
- Estimate (not decided by the owner): no, `A and B` fires once both have been seen, in either order.
- Why: `and` joins two trigger groups symmetrically (`Zfl.g4:189`); the guide's example joins two independent results, `InventoryReserved and PaymentAuthorized` (`ZFL-Flow-Language.mdx:609`).
- Switch: `joinOrdered`, default `false`.
- What changes if wrong: with `true`, B before A leaves the join half done, so E1 may appear on traces where B wins the race.

<a id="fx-a3"></a>
**FX-A3.** Does the join consume its events? If A arrives twice before B, does it fire once or twice? After firing, can a new A, B pair fire it again?
- Estimate (not decided by the owner): it fires at most once per instance; a second A is absorbed, and a new pair does not fire it again.
- Why: the brief keeps "events seen" as a set for joins and ends; no example uses a join ([FX-T4](#fx-t4)); the prototype never ran one (`04_explore.py:70-71`).
- Switch: `joinFires`, default `oncePerInstance`.
- What changes if wrong: with `perPair`, a retry loop that passes through a join can fire it again: E2 and E4 findings change, and the state space grows with the multiset of seen events.

<a id="fx-a4"></a>
**FX-A4.** Does an event used by a join still trigger independent `when A` blocks?
- Estimate (not decided by the owner): yes.
- Why: an event is delivered once to each `when` that names it (brief S2; report 1.3 S1, line 56); a join is one more consumer.
- Switch: `joinEventAlsoSingle`, default `true`.
- What changes if wrong: with `false`, `when A` blocks next to a join become unreachable: E6 findings appear.

<a id="fx-a5"></a>
**FX-A5.** A half-done join forever (A arrives, B never): is that a defect at rest (E1) or valid? Is it cancelled with `timer after A unless B`, or does it need something of its own?
- Estimate (not decided by the owner): it is E1 only when no `end` is reached; it needs nothing of its own, since `timer after A unless B` ([ZFL-X2](zfl-language.md#zfl-x2)) already expresses a deadline.
- Why: E1 is about ends, not leftovers; ZFL-X2 timers arm on an event and disarm on others, which is exactly a join deadline.
- Switch: `halfJoinAtRest`, default `stuckIfNoEnd`.
- What changes if wrong: with `alwaysWarn`, a new warning per half-done join at rest; with `valid`, E1 loses those traces.

<a id="fx-a6"></a>
**FX-A6.** Precedence of `A, B and C`: the grammar says `(A | B) and C`. Confirm.
- Answered by the grammar: `flow_when_trigger: flow_when_trigger_group (AND flow_when_trigger_group)*` and a group is events separated by `,` or `|` (`Zfl.g4:189-190`), so `A, B and C` is `(A or B) and C`. The parser builds it as `triggerGroups` (`ZflListenerImpl.kt:301`).
- Switch: none.
- What changes if wrong: nothing to estimate; a change would be a grammar change, which needs the owner.

<a id="fx-a7"></a>
**FX-A7.** If A and B carry the same field with different values, which one feeds the command input?
- Estimate (not decided by the owner): out of scope for v1, which has no data; a `DataExtension` decides.
- Why: the brief's scope excludes data; [FX-R8](#fx-r8).
- Switch: none.
- What changes if wrong: nothing in v1.

### `async call`

<a id="fx-b1"></a>
**FX-B1.** Does the callee run as its own step, in arbitrary order relative to other deliveries? Is the command message delivered with the same guarantees as events, duplicates included?
- Estimate (not decided by the owner): yes to both: own step, interleaved like a delivery, and duplicated when `delivery` is `atLeastOnce`.
- Why: "`async call` sends the command to another service and ends the step. The continuation happens later" and "the target service owns the command channel" (`ZFL-Flow-Language.mdx:265, 273`).
- Switch: `asyncCall`, default `ownStep`; duplicates follow `delivery` ([FX-S2](#fx-s2)).
- What changes if wrong: if the callee ran in order, fewer interleavings: fewer E1, E3 and E5 traces in flows with async calls (none today, [FX-T4](#fx-t4)).

<a id="fx-b2"></a>
**FX-B2.** Are lines after `async call` in the same block an error, or do they run in the same step? Is the message sent only if the caller's step commits (outbox)?
- Estimate (not decided by the owner): lines after it do not run and are reported (E6); the message is sent only when the caller's step commits.
- Why: the guide says it "ends the step" (`ZFL-Flow-Language.mdx:265`), and its example has it as the last line (`:255-258`); an atomic step ([FX-S1](#fx-s1)) has no partial effects to send.
- Switch: `afterAsyncCall`, default `unreachable`.
- What changes if wrong: with `sameStep`, those lines run, their E6 findings go, and their emits join the caller's step.

<a id="fx-b3"></a>
**FX-B3.** If the callee declares `response` without `emits`, the response has nowhere to go when called asynchronously. Is that an error, or does it become an event?
- Answered by the analyser: it is a warning, "Async responses are not published events" (`ZflSemanticAnalyzer.kt:751-756`, [FX-T5](#fx-t5)). The explorer drops such a response, and the flow goes on only through the callee's `emits`.
- Switch: none.
- What changes if wrong: if a response became an event, E7 and E1 findings on such flows change.

<a id="fx-b4"></a>
**FX-B4.** Is `on` after `async call` an error? The grammar allows it.
- Answered by the analyser: an error, "Async calls do not receive responses" (`ZflSemanticAnalyzer.kt:504-509`). The explorer does not run a flow with errors.
- Switch: none.
- What changes if wrong: nothing in the explorer.

<a id="fx-b5"></a>
**FX-B5.** Can one `do X` be invoked synchronously in one place and asynchronously in another?
- Estimate (not decided by the owner): yes; each call site decides.
- Why: `async` is part of the call line, not of `do` (`Zfl.g4:208`); the analyser checks each call on its own (`ZflSemanticAnalyzer.kt:744-756`).
- Switch: none.
- What changes if wrong: a new finding on the second kind of call site; no check moves.

<a id="fx-b6"></a>
**FX-B6.** If the callee is outside its `from` and silent, the flow stops. Should it be required to declare its behaviour there?
- Estimate (not decided by the owner): not required; it is E5, and E1 if the flow then stops without an end, the same as any command ([FX-S6](#fx-s6)).
- Why: the owner's statement of 2026-11-16 allows silence (report line 234); a requirement would need syntax that does not exist ([FX-G2](#fx-g2)).
- Switch: `outsideFrom`, default `silent`.
- What changes if wrong: E5 on async callees becomes an error-like requirement once G2 has syntax.

### `on … call`

<a id="fx-c1"></a>
**FX-C1.** Does Y run inside the same step as the preceding `call`?
- Estimate (not decided by the owner): yes.
- Why: `on X call Y` is a `call` (`Zfl.g4:209`), and `call` is "inline, same transaction" (`ZFL-Flow-Language.mdx:272`); the analyser builds it as a chained call of the same command (`ZflSemanticAnalyzer.kt:516, 534-536`).
- Switch: `chainedCall`, default `sameStepThenContinue`.
- What changes if wrong: if Y were its own step, races between Y and other deliveries appear: E3 and E5 traces change.

<a id="fx-c2"></a>
**FX-C2.** When Y finishes, does the caller go on with the following lines, or is it an exit, as `on … response` is?
- Answered by [ZFL-R1](zfl-language.md#zfl-r1) (proposed): "`on X call Z` chains instead", it is not an exit; a response of Z that no `on` handles is the happy path and the command goes on. The analyser agrees: a chain ends the command only when every response of Y is handled by an exit (`ZflSemanticAnalyzer.kt:697-704`).
- Switch: `chainedCall`, default `sameStepThenContinue`.
- What changes if wrong: with `sameStepExit`, lines after a chain become unreachable (E6) and the caller's emits on those paths go.

<a id="fx-c3"></a>
**FX-C3.** Do the following `on` lines refer to Y's responses (the "call just before it") or to the first `call`'s?
- Answered by [ZFL-R1](zfl-language.md#zfl-r1), example *A chain*: "`W` is a response of `Z`, not of the call before `X`". The analyser does the same (`ZflSemanticAnalyzer.kt:534-536`).
- Switch: none.
- What changes if wrong: nothing to estimate.

<a id="fx-c4"></a>
**FX-C4.** Do Y's unhandled responses propagate as the caller's responses?
- Estimate (not decided by the owner): no; an unhandled response is the happy path, and the caller goes on.
- Why: [ZFL-R1](zfl-language.md#zfl-r1) says so for any call, and Y is reached by a call.
- Switch: `chainedUnhandled`, default `continue`.
- What changes if wrong: with `propagate`, the caller answers Y's response to its own caller: E7 findings on the outer `call` appear or go.

<a id="fx-c5"></a>
**FX-C5.** Is there a depth or recursion bound (Y calls back)?
- Estimate (not decided by the owner): a call depth of 8; a call chain that comes back to a command already on it is a finding (E4, on the call lines).
- Why: neither the grammar nor the guide bounds it; a step must stay finite for BFS ([FX-R5](#fx-r5)).
- Switch: `callDepth`, default `8`.
- What changes if wrong: if recursion were invalid, it would be an analyser error rather than E4.

### General

<a id="fx-g1"></a>
**FX-G1.** Several `emits` lines without `@outcome`: alternatives or together?
- Estimate (not decided by the owner): alternatives.
- Why: wherever both models declare the command, the ZDL says alternatives: `scheduleFulfillment` has two `emits` lines (`place-order-flow.experimental.zfl:193-194`) and `withEvents [FulfillmentScheduled | FulfillmentFailed]` (`fulfillment-shipping-domain-model.zdl:103`); the same for `capturePayment` (`:205-206`, `payments-processing-domain-model.zdl:153`). The report found the same (1.3 S6, line 64). The guide only says how they are drawn (`ZFL-Flow-Language.mdx:180`).
- Switch: `emitsWithoutOutcome`, default `alternatives`.
- What changes if wrong: with `together`, `scheduleFulfillment` emits success and failure at once: E2 and E3 everywhere downstream, and FX-AC1 and FX-AC2 no longer hold.

<a id="fx-g2"></a>
**FX-G2.** How does a command declare what it does outside its `from`? There is no syntax today. A row `@transition(from: CANCELLED, emits: X)` without `to`? And explicit silence?
- Estimate (not decided by the owner): no syntax is read in v1; every case is E5, silent. The candidate is the report's row without `to` (`@transition(from: CANCELLED, emits: OrderConfirmationRejected)`, report 1.10 C2, line 286), which parses today, and `@transition(from: X)` with neither `to` nor `emits` for explicit silence. Giving it a meaning is a language change and needs the owner.
- Why: the owner's statement (report line 234); no ZDL in Arcadia or Pista Aberta has a row with `emits:` (checked 2026-11-22).
- Switch: `outsideFromSyntax`, default `outcomes` ([CO-R10](command-outcomes.md#co-r10), CO/B2).
- What changes if wrong: with `transitionRowWithoutTo`, declared cases leave E5 and their events join the traces; FX-AC5 "removing a row gives E5" depends on it.
- Proposed answer (owner design, 2026-12-11, not built): a `@failure` without `to`, [CO-R10](command-outcomes.md#co-r10), instead of a `@transition` row without `to`.
- **Answered by the owner 2026-12-21:** outside its `from` a command does nothing: no state change, no event; at most it throws, which is still nothing for the flow. That is the `silent` default of [FX-S6](#fx-s6), now decided, not estimated. Declaring it is optional: in the ZDL a `@failure` without `to` ([CO-R10](command-outcomes.md#co-r10)), in the flow `on { … } noop` ([ZFL-X5](zfl-language.md#zfl-x5)); either one keeps E5 away. No `@transition` row without `to` will be read. [FX/5](../work/backlog.md) is closed by them.

<a id="fx-g3"></a>
**FX-G3.** A creation command (no `from`) when the aggregate already exists: ignored, an error, or another aggregate?
- Estimate (not decided by the owner): ignored (silent, no event) for a single member, reported as an assumption; a new instance for a `[]` member.
- Why: Arcadia states "every policy is a no-op, with no event, when the aggregate is already in a target state of that command" (`place-order-flow.experimental.zfl:67-68`); a `[]` member is several per key by definition ([ZFL-X1](zfl-language.md#zfl-x1)); the prototype only noted it (`04_explore.py:170-171`).
- Switch: `createWhenExists`, default `silent`.
- What changes if wrong: with `overwrite`, a duplicate under `atLeastOnce` resets the member: E3 traces appear; as an error, E5-like findings on creators.

<a id="fx-g4"></a>
**FX-G4.** A `call` across bounded contexts: is it atomic ("same transaction") even though in reality it is not?
- Answered by the user guide: `call` is "inline, same transaction" (`ZFL-Flow-Language.mdx:272`). The explorer follows it; that it is not true across services in production is a modelling choice the guide makes, not one the explorer reopens.
- Switch: `atomicCommand`, fixed `true`.
- What changes if wrong: calls become steps of their own: every `call` adds interleavings, and races like D11 multiply.

<a id="fx-g5"></a>
**FX-G5.** Several `when … do c` for the same `c`: one command with several triggers, or different definitions?
- Estimate (not decided by the owner): one command (one ZDL method, one set of transition rows), with each `when` block's body as the definition for its triggers; a `call c` uses the `do c` block, or the first body in text order.
- Why: a ZDL method exists once per name; [ZFL-R9](zfl-language.md#zfl-r9) makes policies that differ in triggers distinct; the report's D9 saw two definitions of `authorizePayment` that differed (report line 172-173); the prototype ran each `when` with its own body and calls with the first (`04_explore.py:62-65, 180`).
- Switch: none in v1.
- What changes if wrong: if they were different commands, transition rows would be per definition: E5 and E6 move.

<a id="fx-g6"></a>
**FX-G6.** Default delivery: exactly-once or at-least-once?
- Estimate (not decided by the owner): exactly-once by default, at-least-once as an option run in acceptance.
- Why: brief S2; the prototype (`04_explore.py:36`); duplicates were "found, not defended" in the report (line 182-183) because neither model states a guarantee, while Arcadia designs for redelivery in prose (`place-order-flow.experimental.zfl:67-68`).
- Switch: `delivery`, default `exactlyOnce`.
- What changes if wrong: with `atLeastOnce` as default, more states, and findings where a duplicate creates a second instance (G3) or re-runs a command outside its `from` (E5).

<a id="fx-g7"></a>
**FX-G7.** Timer `at Agg.path`: when is it armed, and what if the field changes value?
- Estimate (not decided by the owner): armed once the member holding the field exists, never re-armed; a change of value is invisible, since the explorer has no data.
- Why: [ZFL-X2](zfl-language.md#zfl-x2) "arms it at the instant a view field holds"; data is out of scope.
- Switch: `atTimerArming`, default `onCreate`.
- What changes if wrong: if re-arming were possible, a timer could fire twice: E2 and E4 findings on such flows.

<a id="fx-g8"></a>
**FX-G8.** Overlap with FV-D5 (`[]` members, commands from outside the flow, call responses that pick the transition, timer orders): answer them once, for both the walk and the explorer.
- Answered in part by the owner in [FV-D5](../work/backlog.md) (2026-11-22): a `[]` member is checked for every instance and `none` means no instance; timers may fire before any later step while armed. Taken there as defaults, not by the owner: commands from outside the flow are ignored; a command's transition is the row whose `from` holds the current state.
- Estimate (not decided by the owner) for the rest: a command on a `[]` member applies to every instance in one of its `from` states; the response or event of the command picks among the row's `to` states ([FX-S5](#fx-s5)).
- Why: `releaseStock` and `expireReservation` return `StockReservation[]` (`catalog-inventory-domain-model.zdl:148, 158`) and the flow says "Releases the RESERVED lines" (`place-order-flow.experimental.zfl:276`).
- Switch: `arrayMembers` ([FX-S13](#fx-s13)), `outsideFlowCommands` ([FX-S14](#fx-s14)), `targetState` ([FX-S5](#fx-s5)).
- What changes if wrong: with "any one instance", a `[]` member can end mixed: E3 traces on `StockReservation: RELEASED` appear.

<a id="fx-g9"></a>
**FX-G9.** (Added by the agent.) Several `@transition` rows on one method: alternatives chosen by `from`, or a chain inside one step?
- **Decided by the owner 2026-12-23 (FX-D17, [FX/30](../work/backlog.md)); replaces the decision of 2026-11-28 below.** A step comes only from a call of its command: a `when`, a timer, a `call` or an actor. A `@transition` never starts a step by itself. Several rows of one method are alternatives by `from`, and each call takes one (`rowChaining=alternatives`, the new default; `steps` and `chained` stay for comparison). *Example:* given `@transition(to: REQUESTED)` and `@transition(from: REQUESTED, to: [AUTHORIZED, DECLINED])` on `authorizePayment`, which only `when OrderCreated` calls and which has no `@success` or `@failure`, when the order is created, then Payment goes to `REQUESTED` in one step, no later step follows, and E6 says that the second row is never taken. The name of an event does not lead to a state that only another row of the command has (owner 2026-12-23): if the flow says that call emits `PaymentAuthorized`, Payment still stays in `REQUESTED`. *Why:* the chain showed a step nobody calls. A result that arrives later is another command with its own caller; if the method saves it in the same call, the state in between is not part of the model.
- Replaced. Decided by the owner 2026-11-28: rows that chain run in separate steps (`steps`). *Example:* `authorizePayment` saves `AUTHORIZATION_REQUESTED` in one step; a later step saves `AUTHORIZED`, `DECLINED` or `FAILED` and emits its event; the expiry timer can fire in between and see a payment in flight. Rejected: `alternatives` (Payment stays in `AUTHORIZATION_REQUESTED`, most Arcadia E1 and E5 findings were this) and `chained` in one step (the state in between is never seen, so the race with the expiry is lost).
- Why: `authorizePayment` has a creating row and a row from `AUTHORIZATION_REQUESTED` (`payments-processing-domain-model.zdl:126-127`), and `reauthorizePayment` rows from `FAILED` and from `AUTHORIZATION_REQUESTED` (`:136-137`); the commit that added the second says it "commits AUTHORIZATION_REQUESTED first" (modulith-api 53687b5), which reads as a chain. FV-D5's default picks the row by `from`.
- Switch: `rowChaining`, default `alternatives`; `steps` and `chained` stay for comparison.
- Effect: one row per call, in the explorer and in the walk ([FV-R4](state-machines.md#fv-r4)). A model that saves a state in between in one call, as payments did with `AUTHORIZATION_REQUESTED`, stops there, and E5 or E6 say so.

<a id="fx-g10"></a>
**FX-G10.** (Added by the agent.) What state does a member start in when no command of the flow creates it?
- Estimate (not decided by the owner): its lifecycle's `initial`; members some command of the flow creates start `none`.
- Why: Pista Aberta's `BookingSlotEnded` start (`booking-lifecycle-flow.zfl:63-65`) runs `completeBooking` from `CONFIRMED` (`bookings-domain-model.zdl:414`) on a Booking another flow created, whose `initial` is `CONFIRMED` (`:35`); starting at `none` would make every such flow E8.
- Switch: `initialMembers`, default `noneIfCreatedElseInitial`.
- What changes if wrong: with `allNone`, E8 on most Pista Aberta flows; with `everyState`, more states and more E5.

<a id="fx-g11"></a>
**FX-G11.** (Added by the agent.) A flow without a `view`: explored, and with which members?
- Estimate (not decided by the owner): explored, with one member per aggregate that a command's service names (`service X for (A)` in `systems`, or the ZDL service's aggregates), and a note that the members were inferred.
- Why: none of the six Pista Aberta flows has a view ([FX-T6](#fx-t6)) and FX-AC4 asks them to run; the prototype did the same with the service's first aggregate (`04_explore.py:89-93`).
- Switch: `implicitView`, default `serviceAggregates`.
- What changes if wrong: with `off`, every Pista Aberta flow is *incomplete* and FX-AC4 checks only that it does not crash.

<a id="fx-g12"></a>
**FX-G12.** (Added by the agent.) A `start` with a legacy `@time("…")`: a timer, or a plain start?
- Estimate (not decided by the owner): a timer when the text reads `… after E` with optional `and not A or B …`, armed by E and disarmed by the others, reported as an assumption; any other text is a plain start.
- Why: [ZFL-X2](zfl-language.md#zfl-x2) keeps `@time` as "just an annotation"; the report's flow used `@time` for the expiry (`ZFL-Flow-Language.mdx:281`, report 1.3 S7) and FX-AC1 needs the race; the prototype parsed that pattern (`04_explore.py:146`). Pista Aberta's texts do not match it (`booking-lifecycle-flow.zfl:42, 63`).
- Switch: `legacyTime`, default `afterPattern`.
- What changes if wrong: with `off`, the expiry runs only as a start on its own, D1, D2 and D11 are not found on the report's revision, and FX-AC1 fails.

## Sources

- Brief of 2026-11-22 (`work/flow-explorer-brief.md`, removed after this document; in git history).
- The formal-verification report, sections 1.3, 1.5, 1.9, 1.10: `ivangsa.com/src/content/articles/2026-11-12-whats-wrong-with-spec-driven-development-and-how-to-fix-it.formal-verification-findings-wild.txt`, and its `-files/` folder (`04_explore.py`, `repair.py`, `out_07_*.txt`).
- `Zfl.g4` and `Zdl.g4` on the local `develop` of dsl-kotlin (96019df), read 2026-11-22.
- `ZenWave360.github.io/src/content/docs/ZenWave360/ZFL-Flow-Language.mdx`.
- Examples: `arcadia-editions/arcadia-editions-architecture/business-flows/*.zfl`, `arcadia-editions/arcadia-editions-modulith-api/*.zdl`, `pista-aberta/architecture/`.

Not checked: that any of this runs; FV/2 and FV/3 on `feature/fv-state-machines`; that the report's revision 915d073 parses with today's grammar; the line numbers of the report's revision quoted through the report.
