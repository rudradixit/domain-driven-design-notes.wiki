[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-5-A-Model-Expressed-In-Software) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Part-III-Refactoring-Toward-Deeper-Insight)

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

### Factory

Creation of an object can be a major operation in itself, but complex assembly operations do not fit the responsibility of the created objects. Combining such responsibilities can produce ungainly designs that are hard to understand. Making the client direct construction muddies the design of the client, breaches encapsulation of the assembled object or Aggregate, and overly couples the client to the implementation of the created object.

Shift the responsibility for creating instances of complex objects and Aggregates to a separate object, which may itself have no responsibility in the domain model but is still part of the domain design. Provide an interface that encapsulates all complex assembly and that does not require the client to reference concrete classes of the objects being instantiated. Create entire Aggregates as a piece, enforcing their invariants.

The two basic requirements for any good Factory:

1. Each creation method is atomic and enforces all invariants of the created object of Aggregate. A Factory should only be able to produce an object in a consistent state. For an Entity, this means the creation of the entire Aggregate, with all invariants satisfied, but probably with optional elements still to be added. For an immutable Value Object, this means that all attributes are initialized to their correct final state. If the interface makes it possible to request an object that can't be created correctly, the an exception should be raised or some other mechanism should be invoked that will ensure that no improper return value is possible.
1. The Factory should be abstracted to the type desired, rather the the concrete class(es).

#### When a Constructor is All You Need

The trade-offs favor a bare, public constructor in the following circumstances:

1. The class is the type. It is not part of any interesting hierarchy, and it isn't used polymorphically by implementing an interface.
1. The client cares about the implementation, perhaps as a way of choosing a Strategy.
1. All of the attributes of the object are available to the client, so that no object creation gets nested inside the constructor exposed to the client.
1. The construction is not complicated.
1. A public constructor must follow the same rules as a Factory: It must be an atomic operation that satisfies all invariants of the created object.

#### Designing the Interface

When designing the method signature of a Factory, whether standalone or Factory Method, keep in mind two points:

* _Each operation must be atomic_. You have to pass everything needed to create a complete product in a single interaction with the Factory. You also have to decide what will happen if creation fails, in the event that some invariant isn't satisfied. You could throw an exception or just return a null. To be consistent, considering adopting a coding standard for failures in Factories.
* _The Factory will be coupled to its arguments_. If you are not careful in your selection of input parameters, you can create a rat's nest of dependencies. The degree of coupling will depend on what you do with the argument. If it is simply plugged into the product, you've created a modest dependency. If you are picking parts out of the argument to use in the construction, the coupling gets tighter.

### Repository

A client needs a practical means of acquiring references to pre-existing domain objects. If the infrastructure makes it easy to do so, the developers of the client may add more traversable associations, muddling the model. On the other hand, they may use queries to pull the exact data they need from the database, or to pull a few specific objects rather than navigating from Aggregate roots. Domain logic moves into queries and client code, and the Entities and Value Objects become mere data containers. The sheer technical complexity of applying most database access infrastructure quickly swamps the client code, which leads developers to dumb down the domain layer, which makes the model irrelevant.

A subset of persistent objects must be globally accessible through a search based on object attributes. Such access is needed for the roots of Aggregates that are not convenient to reach by traversal. They are usually Entities, sometimes Value Objects with complex internal structure, and sometimes enumerated Values. Providing access to other objects muddies important distinctions. Free database queries can actually breach the encapsulation of domain objects and Aggregates. Exposure of technical infrastructure and database access mechanisms complicates the client and obscures the Model-Driven Design.

A Repository represents all objects of a certain type as a conceptual set (usually emulated). It acts like a collection, except with more elaborate querying capability. Objects of the appropriate type are added and removed, and the machinery behind the Repository inserts them or deletes them from the database.

For each type of object that needs global access, create an object that can provide the illusion of an in-memory collection of all objects of that type. Set up access through a well-known global interface. Provide methods to add and remove objects, which will encapsulate the actual insertion or removal of data in the data store. Provide methods that select objects based on some criteria and return fully instantiated objects of collections of objects whose attributes values meet the criteria, thereby encapsulating the actual storage and query technology. Provide Repositories only for Aggregate roots that actually need direct access. Keep the client focused on the model, delegating all object storage and access to the Repositories.

[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-5-A-Model-Expressed-In-Software) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Part-III-Refactoring-Toward-Deeper-Insight)