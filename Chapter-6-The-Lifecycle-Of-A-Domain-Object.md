### Aggregates

It is difficult to guarantee the consistency of changes to objects in a model with complex associations. Invariants need to be maintained that apply to closely related groups of objects, not just discrete objects. Yet cautious locking schemes cause multiple users to interfere pointlessly with each other and make a system unusable.

An Aggregate is a cluster of associated objects that we treat as a unit for the purpose of data changes. Each Aggregate has a root and a boundary. The boundary defines what is inside the Aggregate. The root is a single, specific Entity contained in the Aggregate. The root is the only member of the Aggregate that outside objects are allowed to hold references to, although within the boundary may hold references to each other. Entities other than the root have local identity, but that identity needs to be distinguishable only within the Aggregate, because no outside object can ever see it out of context of the root Entity.

* The root Entity has global identity and is ultimately responsible for checking invariants.
* Root Entities have global identity. Entities inside the boundary have local identity, unique only within the Aggregate.
* Nothing outside the Aggregate boundary can hold a reference to anything inside, except to the root Entity. The root Entity can hand references to the internal Entities to other objects, but those objects can use them only transiently, and they may not hold on to the reference. The root may hand a copy of a Value Object to another object, and it doesn't matter what happens to it, because it's just a value and no longer will have any association with the Aggregate.
* As a corollary to the previous rule, only Aggregate roots can be obtained directly with database queries. All other objects must be found by traversal of associations.
* Objects within the Aggregate can hold references to other Aggregate roots.
* A delete operation must remove everything within the Aggregate boundary at once.
* When a change to any object within the Aggregate boundary is committed, all invariants of the whole Aggregate must be satisfied.



[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-5-A-Model-Expressed-In-Software) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-7-Using-The-Language)