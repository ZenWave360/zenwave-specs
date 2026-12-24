# Command outcomes: errors, `@commitOn`, `@success` and `@failure`

<a id="command-outcomes"></a>

**Status:** proposed, designed with the owner 2026-12-11 (decisions CO-D1 to CO-D8 in the [backlog](../work/backlog.md#command-outcomes)). Nothing is built. Proposed: not in the release of 2026-12-11/12, which ships what dsl-kotlin and the SDK already have ([CO-REL](../work/backlog.md#co-release)). It is a ZDL language change, approved in its shape by the owner; the grammar diff of [CO-R1](#co-r1) is confirmed again before it is merged. Goal: a stable release of dsl-kotlin and the SDK with it.

A command today has one return type, several `@transition` `to` states and several alternative events, with nothing linking them. That hides the tree of what a command can do: which `to` goes with which return value or error, and which events go with each. This document adds two layers:

1. **The signature**, read by the code generators: a return type and the errors, as a union, and which errors commit the transaction.
2. **Outcomes**, optional and read only by the checks, the walk, the explorer and the diagrams: `@success` and `@failure`, each one branch of the command.

The generators never read the outcomes ([CO-D4](../work/backlog.md#co-d4)): many services do not need the full graph, and they must generate the same code either way.

## Vocabulary

| Term | Meaning |
| --- | --- |
| **Error** | A name after the return type in a method's union: `Payment \| VoidFailed`. Either an `output`, whose fields are the error's data, or a name declared nowhere, an error with a message only |
| **Commit error** | An error listed in the method's `@commitOn`: the transaction commits when it is thrown |
| **Outcome** | One `@success` or `@failure` on a method: one exclusive branch, from a state to a state, with its return value or error and the events emitted together |
| **Rejection** | A `@failure` with no `to`: the state does not change |

## Example

```zdl
output VoidFailed { reason String, retryable Boolean }

@commitOn(VoidFailed)
@success(to: VOIDED, returns: Payment, events: PaymentVoided)
@success(from: CAPTURE_FAILED, to: VOIDED, returns: Payment, events: [PaymentVoided, CaptureCompensated])
@failure(to: VOID_FAILED, error: VoidFailed, events: PaymentVoidFailed)
@failure(error: PaymentNotFound)
@failure(from: VOIDED, error: AlreadyVoided)
@transition(from: [AUTHORIZED, CAPTURE_FAILED], to: [VOIDED, VOID_FAILED])
voidPayment(id, VoidPaymentInput) Payment | VoidFailed | PaymentNotFound | AlreadyVoided withEvents [PaymentVoided | PaymentVoidFailed | CaptureCompensated]

cancel(id) void | NotCancellable
cancel(id)                        // as today: void, no errors
count() Long                      // a primitive return
```

## The signature

<a id="co-r1"></a>
### CO-R1 (proposed). A method returns a type or `void`, followed by its errors

`service_method_return` becomes `(ID | ID ARRAY | ID OPTIONAL) (OR ID)*`: the first name is the return type, or `void`; every name after a `|` is an error. `void` may be written alone and must be written when there are errors and no return type. An error is the name of an `output`, which carries its data, or a name declared nowhere, which carries only a message; the name of an entity, input, event or enum is an error of the model. A name listed twice is an error of the model. Methods without errors parse and produce the same model as today. *Example:* `cancel(id) void | NotCancellable` returns nothing and may throw `NotCancellable`; `cancel(id) | NotCancellable` does not parse.

<a id="co-r2"></a>
### CO-R2 (proposed). A return type may be a standard field type

The validator accepts as return type an entity, an input, an output, or one of the standard field types (`ZdlParser.STANDARD_FIELD_TYPES`: `String`, `Long`, `Boolean`, `BigDecimal`, …). Today only the first three are accepted (`ZdlModelValidator.kt:394-396`, read 2026-12-11). `[]` and `?` apply as for other types. *Example:* `count() Long` and `exists(id) Boolean` are valid.

<a id="co-r3"></a>
### CO-R3 (proposed). `@commitOn` lists the errors that commit the transaction

`@commitOn(VoidFailed, Other)` on a method, with no brackets, names errors of its union. When one of them is thrown, the transaction commits: the state change is saved and the events are published. Every other error rolls back. A name in `@commitOn` that is not an error of the method is an error of the model. It is an annotation, not a keyword ([CO-D2](../work/backlog.md#co-d2)). *Example:* with `@commitOn(VoidFailed)`, `voidPayment` saves `VOID_FAILED` and publishes `PaymentVoidFailed`, then throws `VoidFailed`; `PaymentNotFound` saves nothing.

## Outcomes

<a id="co-r4"></a>
### CO-R4 (proposed). `@success` and `@failure` declare the branches of a command

Both annotations are optional and repeatable, on service methods and on aggregate commands. Their keys are all optional: `from` (a state or a list), `to` (one state), `returns` (the return type), `error` (one error, `@failure` only), `events` (an event or a list, emitted together). A `@failure` has `returns` or `error`, or neither, never both. On an aggregate command, `returns` and `error` are not allowed, since it has no union. Each outcome is exclusive of the others.

<a id="co-r5"></a>
### CO-R5 (proposed). `@transition` stays an approximation, and outcomes narrow it

`@transition(from, to)` keeps its meaning: without outcomes, every pair of its `from` and `to` is possible, and nothing more is known; with them, only the pairs they cover, and those of a `to` or a `from` that has none ([CO-D3](../work/backlog.md#co-d3)). An outcome without `from` holds for the `from` of the rows that have its `to` and, without `to`, for every state (owner 2026-12-23); with `from`, only for those states. An outcome without `to` leaves the state unchanged. Each pair (`from`, `to`) of an outcome with a `to` must be a pair of some `@transition` row of the method; the pairs of one outcome may come from different rows. An outcome without `to` may name a `from` outside every row: that declares what the command does there ([CO-R10](#co-r10)). *Example:* `@success(from: CAPTURE_FAILED, to: VOIDED, …)` fits `@transition(from: [AUTHORIZED, CAPTURE_FAILED], to: [VOIDED, VOID_FAILED])`; `@success(from: PENDING, to: VOIDED)` does not.

<a id="co-r6"></a>
### CO-R6 (proposed). The outcomes of a method are checked against its signature, and every finding is a warning

As the other state machine checks ([FV-R3](state-machines.md#fv-r3)), warnings on the ZDL, at the outcome or the name that fails:
- a `to` or `from` outside the rows ([CO-R5](#co-r5)); an event not in `withEvents`; a `returns` that is not the return type; an `error` that is not in the union;
- once a method has one outcome, for each of its rows (rows do not chain, [FX-G9](flow-explorer.md#fx-g9)): every `to` needs an outcome that leads to it from a state of that row ("cancelOrder: RETURN_REQUESTED has no outcome."), and every `from` needs an outcome with a `to` of that row that holds there ("cancelOrder: no outcome from SHIPPED."). When no `to` of the row has one, only the `to`s are reported; a `to` that only another row covers is reported with its `from` ("finish: C from B has no outcome."). A pair whose `from` and `to` are both covered, but not together, is left out on purpose (owner 2026-12-24): it gives no finding, does not count to reach a state ([FV-R3](state-machines.md#fv-r3)), and is neither drawn ([CO-R11](#co-r11)) nor explored ([CO-R9](#co-r9)). Every event of `withEvents` and every error of the union must appear in some outcome. *Example:* given `@transition(from: [PLACED, SHIPPED], to: [CANCELLED, RETURN_REQUESTED])`, `@success(from: PLACED, to: CANCELLED, events: OrderCancelled)` and `@success(from: SHIPPED, to: RETURN_REQUESTED, events: ReturnRequested)`, when the ZDL is checked, then there is no finding;
- a `@failure` with a `to` whose `error` is not in `@commitOn`: "VOID_FAILED is not saved: VoidFailed rolls back";
- a `@failure` with `events` whose `error` is not in `@commitOn`: the events are rolled back with it;
- two outcomes whose `from` overlap (an omitted `from` holds for every state), with the same `to` and events; two rejections (no `to`) are told apart by their error.

A method without outcomes gets none of these warnings.

<a id="co-r7"></a>
### CO-R7 (proposed). The model carries the union, `commitOn` and the outcomes

Each service method in the model, on JVM and JS alike, gains `errors` (a list of `{ name, output }`, `output` true when the error is an `output`; empty when there are none), `commitOn` (a list, empty when there is no annotation) and `outcomes`. `returnType` is `null` for `void`, as today for no return. Each outcome is `{ kind: "success" | "failure", from: [..] | null, to: S | null, returns: T | null, error: E | null, events: [..] }`, with `from` `null` when omitted, and a source location. The annotations also stay in `options` and `optionsList`, as every annotation does. Aggregate commands gain `outcomes`. The template-set documentation of the SDK describes these fields (gap 38 of `TEMPLATE-SETS-GAPS.md`).

<a id="co-r8"></a>
### CO-R8 (exists). Generators read the signature and `commitOn`, never the outcomes

A generator reads `returnType`, `errors` and `commitOn`. Adding, changing or removing `@success` and `@failure` does not change a generated file.

## The checks and the graph

<a id="co-r9"></a>
### CO-R9 (proposed). The walk and the explorer take a command's branch from its outcomes

When a command runs on a member and its method has outcomes, the candidate outcomes are those whose `from` holds the member's state, under the row that applies ([FX-G9](flow-explorer.md#fx-g9)). When the flow's branch says what the command emits (its `emits` line, `@outcome`, or the `on` that answers it), the candidates are those whose `events` hold those events. When the branch emits nothing, the candidates that declare no events, if any (a silent branch, such as a timer whose call answers a response no row handles, never takes an outcome that emits); of them, those that change state (a `to` other than the current state), or the others if none does. A rejection whose events hold what the flow emits wins before any row runs, also when the rows chain. When the branch emits nothing and answers a type or an error of the signature, that answer picks the side: a success takes the `@success` outcomes, or the row when there are none; a failure takes the `@failure` outcomes with that `error`, or changes no state when there are none ([ZFL-X8](zfl-language.md#zfl-x8)). Several `@failure` of one error are each an alternative. A failure none of whose `@failure` outcomes holds in the member's state is not explored there when the command has another answer, possible or refused, with the same answers of its own calls. When it is the only answer the flow gives, it is kept, with no state change, if some other outcome of the method holds in that state; if none does, no branch is left (below). Each remaining candidate is one alternative: its `to`, or no change. For events no outcome of the method holds, the command picks as before. This replaces [`targetState`](flow-explorer.md#fx-s5) for that command, with no `namedByEvent` assumption, and answers [FV-D8](../work/backlog.md#command-outcomes) for methods with outcomes. A method without outcomes behaves as today, except that an answer that is an error of its union changes no state. Each trace step and state graph edge ([FX-R7](flow-explorer.md#fx-r7), [FX-R11](flow-explorer.md#fx-r11)) carries its outcome, as `voidPayment failure (VoidFailed)`: command, `success`, `failure` or `rejected`, and the error when there is one; JSON `outcomes`. *Example:* a variant where `voidPayment` emits `PaymentVoidFailed` takes the `@failure` to `VOID_FAILED`; the walk no longer guesses it from the event's name.

**The pairs of the outcomes are respected** (owner 2026-12-23, FX-D17, [FX/30](../work/backlog.md)). When some outcome holds the events the flow emits, but none of those has a `from` with the member's state, that branch of the flow cannot happen there and is not explored. An outcome without `from` holds only where the row that applies has its `to`; without `to`, everywhere (owner 2026-12-23). A success answered by its type (`on Order`) from a state no `@success` holds is not explored, the same as one answered by its event (owner 2026-12-23); a call of another system whose answer nobody hears counts as a success by type, unless only a failure holds there. The events of one `emits` line go together ([FX-S4](flow-explorer.md#fx-s4)): when no outcome holds them all, each one that some outcome holds needs an outcome of the current state, or the whole line cannot happen there; alternatives go on separate `emits` lines. *Example:* given `@transition(from: [CREATED, SHIPPED], to: [CANCELLED, RETURN_REQUESTED])`, `@success(from: CREATED, to: CANCELLED, events: OrderCancelled)` and `@success(from: SHIPPED, to: RETURN_REQUESTED, events: ReturnRequested)`, and a flow whose `cancelOrder` may emit either event, when it runs on an Order in `CREATED`, then only `CANCELLED` with `OrderCancelled` is explored; from `SHIPPED`, only `RETURN_REQUESTED` with `ReturnRequested`. If no branch of the flow is left, the command changes nothing, emits nothing and E5 names the state (the agent's estimate, not decided by the owner); a rejection declared for that state ([CO-R10](#co-r10)) is applied first, with no E5.

<a id="co-r10"></a>
### CO-R10 (proposed). A rejection outside `from` is declared, not E5

A `@failure` without `to` whose `from` holds a state that no row of the method leaves declares what the command does there: no state change, and it answers what it declares, with no other branch explored:

| The `@failure` declares | Answer |
| --- | --- |
| `events` | they are emitted |
| an `error` or `returns` the flow names | that answer; the caller's `on` for it fires |
| a `returns` the flow does not name | the failure the caller's `on` handles, or one the flow marks `@failure` |
| the member a `call … returns M` asks for | the member as it is; no event |
| nothing (bare `@failure`), or no `@failure` | `none`, silent; the caller goes on ([FX-D15](../work/backlog.md)) |

When the flow has no branch matching the declaration, the run is silent. The walk and the explorer apply it, the explorer noting `rejected: …` on the step, and report no E5 ([FX-R6](flow-explorer.md#fx-e5)) for that state. This answers [FX-G2](flow-explorer.md#fx-g2) with outcomes instead of a `@transition` row without `to`, and is the syntax [FX/5](../work/backlog.md) waits for: `outsideFromSyntax` reads outcomes by default. *Example:* `@failure(from: VOIDED, error: AlreadyVoided)` makes a duplicate `voidPayment` a declared rejection, not E5.

<a id="co-r11"></a>
### CO-R11 (proposed). The state machine diagram labels edges by outcome

In the state machine diagram ([FV-R7](state-machines.md#fv-r7)), a method with outcomes draws one edge per outcome with a `to`, labelled `voidPayment ✓` for a success and `voidPayment ✗ VoidFailed` for a failure; a pair of its rows with no outcome is drawn as today, with ⚠, when its `to` or its `from` has none ([CO-R6](#co-r6)); a pair that the outcomes leave out is not drawn, neither here nor in the plain diagram of the documentation. Rejections are not drawn. The [CO-R6](#co-r6) warnings of the aggregate are listed with the FV-R3 ones.

## Generated code

<a id="co-r12"></a>
### CO-R12 (exists). Each error is an unchecked exception that carries its output, and commit errors do not roll back

The SDK generates one exception class per distinct error, extending `RuntimeException`, named `<Error>Exception` unless the name already ends in `Exception`, or in `Error` for an error that is not an `output` (an output `GatewayError` gets `GatewayErrorException`, so the exception never takes its DTO's name), in one package per module. An error that is an `output` gets a constructor taking that output, one taking the output and a message (the `detail` of its Problem Details response, [CO-R15](#co-r15); the error name by default), and a `getError()` returning it; the output stays a plain DTO, generated as every output, so it may also be used as a return type or elsewhere. An error declared nowhere gets a message constructor only ([CO-D7](../work/backlog.md#co-d7)). The service interface documents the errors it may throw. A method with `@commitOn` gets its framework's no-rollback attribute for those classes:

| Target | Generated |
| --- | --- |
| Java, Spring (JPA and MongoDB) | `@Transactional(noRollbackFor = { VoidFailedException.class })` |
| Kotlin, Spring | `@Transactional(noRollbackFor = [VoidFailedException::class])` |
| Java, Quarkus | `@Transactional(dontRollbackOn = { VoidFailedException.class })` (exists) |

Unchecked, so callers do not change ([CO-D2](../work/backlog.md#co-d2)). A commit error only commits on the method that declares it: a caller running in the same transaction without the attribute marks the transaction rollback-only. The generated service methods are the boundary, so this matters only to hand-written callers, and the user docs say so. *Example:* `throw new VoidFailedException(new VoidFailed().withReason("gateway timeout"))` in `voidPayment` saves `VOID_FAILED`; the same exception thrown in a hand-written `@Transactional` caller that lacks the attribute rolls it back.

<a id="co-r15"></a>
### CO-R15 (exists). OpenAPI declares a response per error, and controllers map exceptions to it

`zdl-to-openapi` adds one response per error to the operation of a method, as Problem Details (RFC 9457, `application/problem+json`): the status comes from the method's HTTP annotation, `@post(errors: { VoidFailed: 409, PaymentNotFound: 404 })`, and defaults to `422`. A shared `ProblemDetails` schema (`type`, `title`, `status`, `detail`, `instance`, and `error`, the error name) is added once to `components`; an error that is an `output` gets `<Output>Problem`, `allOf` `ProblemDetails` and a required `data` with the output's schema, so the output never collides with the standard members; an error declared nowhere uses `ProblemDetails`. Errors with the same status are one response whose schema is a `oneOf`. `openapi-controllers` generates the handler that turns each `<Error>Exception` into a `ProblemDetail` with its status, `title` and `error` the error name, `detail` the message and `data` the `getError()` output. *Example:* `voidPayment` gets `"409"` with `$ref: VoidFailedProblem` and `"404"` with `$ref: ProblemDetails`; the body of a 409 is `{"type": "about:blank", "title": "VoidFailed", "status": 409, "detail": "VoidFailed", "error": "VoidFailed", "data": {"reason": "gateway timeout", "retryable": true}}`.

<a id="co-r13"></a>
### CO-R13 (exists). A primitive return type is generated as its wrapper

`count() Long` is generated as `Long count()` in Java, `fun count(): Long` in Kotlin, with no mapper call for the return. `?` gives `Optional<Long>` in Java and `Long?` in Kotlin, as for other types. A `Blob`, `AnyBlob` or `ImageBlob` return is `byte[]` in Java and `ByteArray` in Kotlin; `zdl-to-openapi` declares it as a binary download (`string`/`binary`, `Content-Disposition`), as `@filedownload`, and the controller returns it as a `ByteArrayResource`. `TextBlob` is `String`.

<a id="co-r14"></a>
### CO-R14 (exists). Template sets see the same fields

`method.errors` (with the output of each), the exception class name of each error, `method.commitOn` and the wrapper type of a primitive return are in the model a template set receives, with the helpers the Java templates use, so a set generates the same exceptions and attributes as the built-in templates. *Example:* the Quarkus set renders `dontRollbackOn` from `method.commitOn`.

## Not now

- `errors: sealed`: a generator option that returns a sealed result (Either style) instead of throwing ([CO-D1](../work/backlog.md#co-d1)). The union of [CO-R1](#co-r1) is what it would read.
- Linking an outcome to a ZFL `@outcome` by name, and checking ZFL `on X response Y` against the ZDL errors.
- Errors in UIs: `@ui(onSuccess, onFailure)` keyed by result type, in the UI template sets: [UI navigation](../roadmap/ui-navigation.md).

## Open questions

<a id="co-q1"></a>
**CO-Q1.** The package of the generated exceptions. Proposal: `<basePackage>.core.inbound.errors`, beside the inbound port that declares them. Answered by the owner 2026-12-11: layout key `inboundErrorsPackage`, beside `inboundDtosPackage` (an error's output stays in the inbound dtos package, so nothing outbound depends on it); each layout names it as its dtos package, singular or plural: `core.inbound.errors` (default, clean hexagonal), `service.errors` (layered), `errors` (simple domain), `<inbound>.error` (clean architecture, hexagonal). An outbound adapter does not throw these: it throws its own exception and the service translates it.

<a id="co-q2"></a>
**CO-Q2.** An error with the name of an entity, input, output, event or enum: an error of the model, a warning, or allowed? Answered by the owner 2026-12-11: an `output` is the error's data; any other type is an error of the model ([CO-R1](#co-r1), [CO-R12](#co-r12)).

<a id="co-q3"></a>
**CO-Q3.** Errors on aggregate commands (`aggregate_command` has no return today). Proposal: not now; outcomes there have only `from`, `to` and `events`.

<a id="co-q4"></a>
**CO-Q4.** Does a rejected transition the ZDL does not declare keep throwing `IllegalStateException` (gap 36 of `TEMPLATE-SETS-GAPS.md`)? Proposal: yes, unchanged in this release; a typed exception is gap 36's own work.
