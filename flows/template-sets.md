# Template sets: what an author can use

What the author of a template set (`zenwave-templates.yml`, Handlebars templates, JS helpers) can rely on from
zenwave-sdk to generate the screens of a service, and the convention that every set with a UI follows. Breaking it
breaks the sets of `zenwave-sdk-template-examples` and those of other people.

Status 2027-01-01: it all exists, local: the SDK part, TS-R1 to TS-R13 and TS-R17, in zenwave-sdk `feature/ui-sets`; `helpers/framework.js` in `springmvc-jte`, `node-ssr-htmx` (deprecated), `blood-fullstack` and `exact-spa`, in zenwave-sdk-template-examples `feature/ui-sets` (backlog: [template sets with a UI](../work/backlog.md#ui-sets)). What already
exists, such as slots, `include` and the way to override a helper, is documented with the SDK, in `TEMPLATE-SETS.md` and
`ZDL-PROJECT.md`.

## Scope

**In:** `forEach` in the manifest, the new functions of the libraries `zdl`, `naming` and `ui`, the role of a method, and
`helpers/framework.js`.

**Out:** how each set draws its pages, i18n, example data, and the sets without a UI. Where a command goes afterwards is
in [UI navigation](../roadmap/ui-navigation.md); this document only says how a set reads it.

| Who | Owns |
| --- | --- |
| zenwave-sdk | `forEach`, the libraries, and what a method is ([TS-R9](#ts-r9)) |
| zenwave-sdk-template-examples | `helpers/framework.js` of each set, and its templates |

**Only additions.** What the SDK functions of today return does not change, `naming.kebabCase` included.

## forEach in the manifest

<a id="ts-r1"></a>
**TS-R1 (exists). An entry can go over a list that a helper returns.** `forEach` is one Handlebars expression whose
value is the list, and `as` is the name of the element. The entry makes one file for each element.

```yaml
- forEach: '{{uiPages "list" zdl}}'
  as: page
  template: templates/jte/views/list.jte.hbs
  target: 'src/main/jte/{{page.file}}.jte'
```

It is for any list, not only for screens. *Example:* `forEach: '{{zdl.allErrors zdl}}'` with `as: error`. A map is read by
its values, as `{{#each}}` does: `forEach: '{{zdl.entities}}'` goes over the entities.

<a id="ts-r2"></a>
**TS-R2 (exists). The element is in `target`, `when` and the template, by its name, beside the rest of the model.** They
see what they see today (`zdl`, `layout`, the options) and the element. `overwrite`, `format` and `raw` work as in any
entry. `when` is asked for each element, and `forEach` is evaluated once.

<a id="ts-r3"></a>
**TS-R3 (exists). `slot` is optional with `forEach`.** Without it the entry is evaluated once, as in `single`. With it, the
list is asked for each thing of the slot, and sees it. *Example:* `slot: service` with `forEach: '{{uiForms service zdl}}'`.
An entry without `forEach` still needs its `slot`.

<a id="ts-r4"></a>
**TS-R4 (exists). Nothing in the list, no files.** An empty list, `null` or no value generates nothing, without a warning.

<a id="ts-r5"></a>
**TS-R5 (exists). Errors say which entry and why.** Before generating, and in `TemplateSetCheck`:

- `forEach` without `as`, or `as` without `forEach`;
- `as` that is not a name (letters, digits and `_`, not starting with a digit), or that hides `zdl`, `context`,
  `generator`, `layout`, a key of its slot or an option of the set;
- `forEach` that is not exactly one `{{...}}` expression, or with a syntax error.

While generating: a value that is not a list or a map (*"forEach must return a list, it returned a string"*), and two
elements that write the same file, which today would leave only the last one.

`TemplateSetCheck` shows the expression in the table of entries. It does not run it, except in the test cases.

<a id="ts-r6"></a>
**TS-R6 (exists). Only in sections that read a ZDL.** In a section of the AsyncAPI generator `forEach` is a validation error.

## Helper libraries

All of them follow the rules of the libraries that exist: a set lists the ids in `helpers:`, they are `{{zdl.x ...}}` in
Handlebars and `helpers.zdl.x(...)` in JS, they receive all they need, and the model (`zdl`) is the last required
parameter. They return data, never code of a language or of a framework.

"The aggregate" of a service is its first one, as in [UN-R2](../roadmap/ui-navigation.md#un-r2); for a service of an
`aggregate X (Root)` it is its root entity.

<a id="ts-r7"></a>
**TS-R7 (exists). `zdl`: what a method is.**

| Function | Returns | Fails |
| --- | --- | --- |
| `methodRole(method, service, zdl)` | One of `list`, `create`, `get`, `delete`, `update`, `action`, `other` ([TS-R9](#ts-r9)) | never |
| `actionName(method, service, zdl)` | The action in kebab-case. The end of its HTTP path, after the last `{variable}`, wins: `@post("/{id}/void")` gives `void`. Else the name of the method without the words of the aggregate: `pauseSubscription` gives `pause`. A method that is only the aggregate keeps its name | never |
| `transitionFrom(method)` | The `from` states of its `@transition`, always a list; empty when any state is valid | never |
| `typeRules(typeName, zdl)` | The rules of an entity, input or output: those of `rules (Type)`, then those that the type and its fields name in `@rules`. Once each, with the shape of `methodRules`. Also those that a command names: to leave them out is a decision of the screen | never; a name that is not in the model has none |
| `operation(method, zdl)` | The operation of the OpenAPI that the model provides, `openapi(provider)`, with its `path` and `httpMethod` added; found by `operationId`, as in the OpenAPI slots. `null` when there is none | never |

<a id="ts-r8"></a>
**TS-R8 (exists). `naming`: words.**

| Function | Returns |
| --- | --- |
| `words(name)` | The words as they are written, separated as the `humanize` helper does: `paymentMethod` is `payment`, `Method`; `URLShortener` is `URL`, `Shortener`; `address2Line` is `address2`, `Line` |
| `humanize(name, case?)` | The same text as the `humanize` helper: `Payment method`, `URL shortener`, `Address2 line`. `case` is `sentence` (by default), `lower` or `title`; another one fails |
| `capitalize(text)` | The first letter in upper case and the rest untouched: `uRL` gives `URL` |

`null` gives `null`, and `words` an empty list.

<a id="ts-r9"></a>
### The role of a method

**TS-R9 (exists). The role comes from the shape of the method, and is the same in every set.** The first one that
applies, in this order:

| Role | When | Example |
| --- | --- | --- |
| `list` | `@paginated`, or it returns an array | `@paginated listCustomers() Customer[]` |
| `create` | without id, with an input, and not `@get` | `createSubscription(SubscribeInput) Subscription` |
| `get` | with id, without input, without `@transition`, returns the aggregate, has no HTTP annotation other than `@get`, and is `@get`, or optional, or is named `get`, `find`, `read`, `load` or `show...` | `getCustomer(id) Customer?` |
| `delete` | with id, without input, without `@transition`, and is `@delete`, or returns nothing and is named `delete...` or `remove...` | `deleteCustomer(id)` |
| `update` | with id and input, without `@transition`, not `@get`, and the input is the aggregate or it is named `update...` | `updateCustomer(id, Customer) Customer` |
| `action` | any other with id, unless it is a query | `pauseSubscription(id, PauseInput) Subscription` |
| `other` | the rest: it has no screen | `@get countCustomers() Long` |

A **query** is a method with `@get`, or one without `@transition` nor another HTTP annotation that returns something and is
named `get`, `find`, `read`, `load`, `show`, `list`, `search` or `count...`.

A name is matched by its first word: `readyBooking` is not named *read*.

Doubtful cases:

- `cancelBooking(id) Booking` with `@transition` is an `action`, and so is `removeSeat(id) Booking`: it is named *remove*, but
  it returns something, so the aggregate is still there.
- `@delete("/{id}") closeAccount(id)` with `@transition` is an `action`: it changes the state and deletes nothing.
- `getCustomerStats(id) CustomerStats` is `other`: it is a query, and not of the aggregate. It is not a button.
- `updateAddress(id, AddressInput)` with `@transition` is an `action`: its button is only for some states.
- `listBookingsOfCourt(id) Booking[]` is a `list`, but not the list page of the service, which has no id.
- `register(RegisterInput)` returns nothing and is a `create`: afterwards it goes to the list ([UN-R1](../roadmap/ui-navigation.md#un-r1)).
- `@post("/search") searchCustomers(Criteria) CustomerSummary` is a `create` by its shape. A search that returns an array is a
  `list`; for the others the set redefines `uiMethodRole` ([TS-R14](#ts-r14)).
- A service with two methods with the role `get` has one detail page, that of the first one.

<a id="ts-r10"></a>
### The `ui` library

**TS-R10 (exists). `services(zdl)`** returns the services with `@ui`, in the order of the model. Without any, an empty list.

<a id="ts-r17"></a>
**TS-R17 (exists). What every set asks about a service with `@ui`:**

| Function | Returns |
| --- | --- |
| `aggregate(service, zdl)` | The entity of its pages: the first aggregate of `for (...)`, or the root of it. `null` without one |
| `serviceName(service)` | `StaffDesk` for `StaffDeskService`: two services of one aggregate do not share their files |
| `serviceTitle(service, zdl)` | The name of its pages: `Subscriptions`, or `Staff desk` when the service is not named after its aggregate. `OrderService for (CustomerOrder)` is `Customer orders` |
| `aggregateLabel(service, zdl)` | The aggregate in a text, `subscription` |
| `statusField(service, zdl)` | The name of the field of the `@lifecycle` of the aggregate, or `null` |
| `key(method, service, zdl)` | `[{ name, type }]`: the id, with a null `type`, or the natural id fields. Empty for a method without an id |

`key` fails, naming the method, for `@natural id` in an aggregate without `@naturalId` fields.

<a id="ts-r11"></a>
**TS-R11 (exists). `navigation(method, service, zdl, pages?)` reads and checks the `@ui(onSuccess, onFailure)` of a command.**

```js
{ onSuccess: { page: 'details', redirect: true, written: false, parts: [] },
  onFailure: [ { error: 'VoidFailed', exceptionName: 'VoidFailedException', page: 'path', redirect: true, written: true,
                 parts: [ { text: '/help/' }, { param: 'code', from: 'key' } ] } ] }
```

- `page` is `list`, `details` or `path`; `redirect` is false for a page that is rendered in the same request
  ([UN-R3](../roadmap/ui-navigation.md#un-r3)).
- `written` is false when the model says nothing. `onSuccess` is then the default of [UN-R1](../roadmap/ui-navigation.md#un-r1), so a
  template does not decide it: the detail of the aggregate that it returns, when there is a detail page; else the list; `page: null`
  when the service has neither. After a `delete`, always the list: what it returns is no longer there.
- `onFailure` has only the errors that are written, in their order.
- `parts` are the pieces of a path ([UN-R6](../roadmap/ui-navigation.md#un-r6)). `from` says where the value is: `key`, the id or natural id of
  the method; `base`, a variable of the path of `@ui` of the service; `result`, a field of the returned aggregate, only in `onSuccess`.
- `pages` is `{ list, details }`, which pages the service has. By default the SDK looks for a `list` without id and a `get`. A set that gives
  other roles passes its own.

It fails, naming the method, for: an unknown page; a page that the service does not have; `...Details` in a command without an id to
show; an error that the method does not declare; an `onFailure` that is not a page for each error; an unknown `{parameter}`; a path without `redirect:`.

<a id="ts-r12"></a>
**TS-R12 (exists). `controlKind(field)`** returns the control for a field:

| Field | Control |
| --- | --- |
| `@widget("x")` | `x`, whatever its type |
| an enum | `select` |
| `Boolean` | `checkbox` |
| `Integer`, `Long` | `number` |
| `BigDecimal`, `Float`, `Double` | `decimal` |
| `LocalDate` | `date` |
| `LocalDateTime`, `Instant` | `datetime-local` |
| `LocalTime`, which is not a type of the ZDL today | `time` |
| `TextBlob`, or a `String` with a `maxlength` over 255 | `textarea` |
| `Blob`, `AnyBlob`, `ImageBlob` | `file` |
| the rest | `text` |

<a id="ts-r13"></a>
**TS-R13 (exists). `formModel(typeName, zdl)` is the form of an entity or an input.** `{ type, items, types }`, where each item has `kind`,
`name`, `required` and `validations`:

| `kind` | What it is | It also has |
| --- | --- | --- |
| `field` | a simple value or an enum: one control | `field`, `control` ([TS-R12](#ts-r12)) |
| `values` | an array of them, `String[]` | `field`, `control` of one value |
| `ref` | a relationship to one entity that is another aggregate. Its name ends in `Id`: `customerId` | `type`, `relationship`. The type of the id is a decision of the set |
| `object` | a nested type | `type`, `items`, `requiredNames` |
| `rows` | an array of a nested type, or a relationship to many | `type`, `items` |

- The field of the `@lifecycle` is not in the form: transitions change it. Of the relationships, only those of the owner side that have a field.
- In an optional `object` nothing is `required`, because the person can leave it empty. `requiredNames` has what has to be filled in
  when something of it is, without the `Boolean` fields: a checkbox always has a value.
- `types` has each nested type once, `{ type, items, optional, requiredNames }`, for a set that writes a class for each one. `optional` only when it is so
  everywhere it is used.

It fails for a type that is not in the model, a type that contains itself, and a collection of nested types inside a nested type.

## helpers/framework.js

<a id="ts-r14"></a>
**TS-R14 (exists). Each set with a UI has `helpers/framework.js`: which screens it makes of a service with `@ui`, and how they are called.** It is the first file
to read and the one to customise. Templates only draw what it returns. Its public functions have the same name and parameters in every set; one that makes
no sense in a set is not there.

| Function | Says | By default |
| --- | --- | --- |
| `uiPlan(service, zdl)` | All about a service: its pages, its commands and its texts. It only puts the others together | |
| `uiPages(kind, zdl)` | The pages of that kind of all the services, for `forEach`. Each has at least `kind`, `file` and `service` | |
| `uiMethodRole(method, service, zdl)` | What a method is | `zdl.methodRole`, and `other` for a method that only the system calls: with `@listener`, and without `@ui` or an HTTP annotation |
| `uiRoute(method, service, zdl)` | Its path, without the one of `@ui`, also for the list and the detail page. The variables of the key go together | the key and `zdl.actionName`; nothing for the list |
| `uiLabel(method, service, zdl)` | The text of its button | the name without the aggregate, `Pause`; `New subscription` for a `create...`, `Save` for the update |
| `uiSubmit(method, service, zdl)` | The text of the button that sends its form | `Save` to create, else `uiLabel` |
| `uiTitle(method, service, zdl)` | The title of its page | `Subscriptions`, `Subscription`, `Edit subscription`, `Pause subscription` |
| `uiConfirm(method, service, zdl)` | The question before doing it, or nothing | `Pause this subscription?` |
| `uiDone(method, service, zdl)` | The message after it | `Subscription created`, `Pause subscription: done` |
| `uiNavigation(method, service, zdl)` | Where it goes afterwards | `ui.navigation`, with the pages that `uiMethodRole` gives |
| `uiControlKind(field)` | The control of a field in a form | `ui.controlKind` |
| `uiColumns(method, service, zdl)` | The fields in the table of a list | the texts of the aggregate; all the simple fields of an output |

<a id="ts-r15"></a>
**TS-R15 (exists). One function is redefined in a file that is loaded later.** The rest of the set uses the new one, also inside
`framework.js`, because the files share one scope.

```yaml
helpers: [ zdl, naming, ui, helpers/framework.js, helpers/mine.js ]
```

```js
// helpers/mine.js
function uiLabel(method, service, zdl) {
  return method.name === 'pauseSubscription' ? 'Put on hold' : helpers.naming.humanize(helpers.zdl.actionName(method, service, zdl));
}
```

The new function takes the place of the old one and cannot call it: what it needs is in the SDK libraries. `TemplateSetCheck` lists what is redefined. To change a library function for everything, `helpers.ui.controlKind = function (field) {...}` also works.

<a id="ts-r16"></a>
**TS-R16 (exists). What starts with `_` belongs to its file.** What can be customised has no `_`, and a file does not use the `_` functions of another.
What two sets need goes to the SDK, and a set does not include another only for its helpers.

## Open questions

None.
