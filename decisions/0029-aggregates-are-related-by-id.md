# 0029. Aggregates are related by id, and JPA has a read-only shortcut

**Status:** accepted by the owner, 2027-01-02.

**Context.** In DDD, aggregates have no relationships with each other. ZDL lets you write one, and the JPA generator then makes an editable object that cascades to the other aggregate. Nothing said so, and the documentation recommended it.

**Decision.**

- The linter of zenwave-sdk warns about every relationship between two aggregates, of any type: `zdl.aggregate-relationship`.
- A `ManyToOne` is accepted with `addRelationshipsById true` in the `config` of the ZDL. The code then has an editable id, and a read-only object without cascade. A required relationship is `@NotNull` only in the id.
- The option belongs in the ZDL, not in the `.zw`: the linter reads it there, and it is part of the model.
- The documentation recommends the id, and this shortcut only for aggregates that share a module and a database.

**What the shortcut gives and costs.** The id is documented: the model says what it points to. In exchange, reading through the object leaves the consistency boundary of the aggregate.

**Not changed.** What the generators write without the option, or for the other types. `OneToOne`, `OneToMany` and `ManyToMany` between aggregates keep their cascade also with the option, so the linter still warns about them.

**Rejected.** That the generator fails without the option: the change is the warning and the documentation, not the code.
