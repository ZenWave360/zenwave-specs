# UI navigation by command result

Where a server-rendered UI goes after a command: the `@ui(onSuccess, onFailure)` annotation on a
method of a `@ui` service, read by the UI template sets of `zenwave-sdk-template-examples`
(`springmvc-jte`, `blood-fullstack`, `exact-spa`; `node-ssr-htmx`, named below, was removed on 2027-01-02). It answers the "Errors in UIs" item of
[command outcomes](../dsl-kotlin/command-outcomes.md#not-now) and relies on
[CO-D8](../work/backlog.md#co-d8): outcomes have no `name:`, UIs navigate by result type.

How a set reads it from the SDK, as data: `ui.navigation`, [TS-R11](../flows/template-sets.md#ts-r11).

Status 2026-12-16: UN-R1 to UN-R5 exist in the Spring sets, UN-R6 in the Spring and Node sets, UN-R7 in the Node sets.
Since 2027-01-01 every set reads it with `ui.navigation`, and the Thymeleaf set (`springmvc`) is gone. `exact-spa` follows `onSuccess`
and only checks `onFailure`: the error stays in the screen that sent the command.
Work: [backlog](../work/backlog.md#ui-navigation).

```zdl
@ui(onSuccess: "paymentDetails", onFailure: { VoidFailed: "paymentDetails", PaymentNotFound: "redirect:paymentsList" })
voidPayment(id, VoidPaymentInput) Payment | VoidFailed | PaymentNotFound
```

## Rules

<a id="un-r1"></a>
### UN-R1 (exists). Default without the annotation

A command redirects (Post/Redirect/Get) with a flash message: to the form page of the aggregate
when it returns the aggregate, else to the list; after a delete, to the list. A create is a method without id, with an input
(the aggregate or an `input`); the backend generates its body (`save`)
only when it is named `create<Entity>`, so models keep the domain words in the input
(`createSubscription(SubscribeInput)`).

*Changed 2027-01-01, proposed until the sets are migrated:* a create that does not return the aggregate also
has its page, and goes to the list. Until then it had to return it. Which method is what is now one table for all the
sets, [TS-R9](../flows/template-sets.md#ts-r9).

<a id="un-r2"></a>
### UN-R2 (exists). Pages by convention

A page is named, not declared: `<instancePlural>List` (needs a list method) and
`<instance>Details` (the form page of an id, needs the get method). An unknown page fails the
generation.

<a id="un-r3"></a>
### UN-R3 (exists). Redirect or forward

`"redirect:<page>"` redirects with a flash message (`message` on success, `error` on failure).
A bare `"<page>"` forwards: the handler of the page renders it in the same request, with the
message. *node-ssr-htmx:* every command ends in Post/Redirect/Get, so a bare page also redirects.

<a id="un-r4"></a>
### UN-R4 (exists). `onFailure` keyed by error

Each key is an error of the method's result union ([CO-R1](../dsl-kotlin/command-outcomes.md#co-r1));
it gets its own handler before the default one (an error flash back to the form page). An error
the method does not declare fails the generation, and so does `<instance>Details` on a method
without id. On `onSuccess`, `<instance>Details` needs the id or the returned aggregate (proposed 2027-01-01: today
it is not checked).

<a id="un-r5"></a>
### UN-R5 (exists in the Spring sets). The route key comes from the method

The detail route and the redirects use the key of the method, not the REST path: `{id}` typed as
the model id, or the `@naturalId` fields for `method(@natural id)`, one segment each
(`/{year}/{code}`). A service that mixes id and natural id fails the generation.

<a id="un-r6"></a>
### UN-R6 (exists). Redirect to a path with parameters

`"redirect:/customers/{customerId}"`: a value whose page starts with `/` is an application path,
not prefixed with the `@ui` base, so a command can land on another service's page. Each
`{param}` is resolved at generation time from, in order:

1. the key of the method (UN-R5): `{id}`, or the natural id fields;
2. a variable of the `@ui` path of the service, `@ui("/{clubSlug}/desk")`, with the value of the current request;
3. on `onSuccess` of a method that returns the aggregate, a field of the returned aggregate.

An unknown parameter fails the generation. Values are URL-encoded as path segments. A path is
only valid with `redirect:` (no handler to forward to).

*Built* 2026-12-16 (examples `0c35b19`): the plan helper of the Spring sets (now `helpers/java.js` of `springmvc-jte`)
parses the path into a Java string expression (`segment(...)`, `UriUtils.encodePathSegment`), each
navigate partial has one more branch, and a handler whose path reads the returned aggregate keeps it
in a variable; `node-ssr-htmx` builds the URL (`encodeURIComponent`). Test model
`models/ui-redirect-paths` (examples repo), in `springmvc-jte` and `node-ssr-htmx`.
Per UN-Q1's proposal, `onFailure` paths take only the method key.

<a id="un-r7"></a>
### UN-R7 (done, set removed). `onFailure` in node-ssr-htmx

The set was removed on 2027-01-02. The part of `nodejs-rest-api` stays.

**Why it was missing.** Not a limit of Node or htmx: `nodejs-rest-api`, the backend under
`node-ssr-htmx`, did not generate command outcomes. It had generic errors (`DomainError`,
`InvalidTransitionError`, `ConflictError`) and no class per method error, so a route had nothing
to catch. `@natural id` still fails the generation in that set with a message.

**What.** In `nodejs-rest-api`, what the Quarkus set does for command outcomes (port 3d80877 in
the examples repo, ~230 lines; [CO-R8](../dsl-kotlin/command-outcomes.md#co-r8),
[CO-R12](../dsl-kotlin/command-outcomes.md#co-r12) to
[CO-R15](../dsl-kotlin/command-outcomes.md#co-r15)):

- one error class per error of the model (`VoidFailedError extends CommandError`, a base of its
  own: `DomainError` stays the validation error), carrying the error's `output` as `data`;
- the service throws them; `@commitOn(...)` commits the transaction before rethrowing;
- REST: the status of each error (`@post(errors: { VoidFailed: 409 })`) as Problem Details;
- primitive and `Blob` returns, and REST paths whose id is not named `id` (`{paymentId}`);
- then in `node-ssr-htmx`: one `instanceof` branch per `onFailure` key, redirecting (UN-R3).

**How.** Exceptions, as [CO-D1](../work/backlog.md#co-d1) decides for now: TypeScript `Error`
subclasses and `instanceof`, which is how the set already handles `DomainError`. A discriminated
union result (`{ kind: 'VoidFailed', ... }`, a `switch` the compiler checks) is idiomatic
TypeScript too; it is the later `errors: sealed` option of command outcomes, not this work. The
errors come from `helpers.zdl.methodErrors(method)`, already in the SDK (CO-R14): no SDK change.

**Done when** `node-ssr-htmx` generates and builds `models/payments-command-outcomes`. Done
2026-12-16 (examples `6e4a46f`, `40e00f0`), with `BigDecimal` fields in the Node sets, which the
model needs.

*Cost:* one to two days, mostly `nodejs-rest-api`; the UI part is small.

## Open questions

<a id="un-q1"></a>
**UN-Q1.** UN-R6 on `onFailure`: may a path use the fields of the error's `output`
(`{reason}`)? Proposal: no, only the method key; error data belongs in the message, not the URL.
