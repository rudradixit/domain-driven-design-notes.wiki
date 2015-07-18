## Associations

_For every traversable association in the model, there is a mechanism in the software with the same properties_. 

There are at least three ways of making associations more tractable:

1. Imposing a traversal direction
1. Adding a qualifier, effectively reducing multiplicity
1. Eliminating nonessential associations

## Entities (a.k.a. Reference Objects)

Many objects are not fundamentally defined by their attributes, but rather by a thread of continuity and identity.

Some objects are not defined primarily by their attributes. They represent a thread of identity that runs through time and often across distinct representations. Sometimes such an object must be matched with another object even though attributes differ. An object must be distinguished from other objects even though they might have the same attributes. Mistaken identity can lead to data corruption.

An object defined primarily by its identity is called an Entity. They have life cycles that can radically change their form and content, but a thread of continuity must be maintained. Their identities must be defined so that they can be effectively tracked.

When an object is distinguished by its identity, rather than its attributes, make this primary to its definition in the model. Keep the class definition simple and focus on lifecycle continuity and identity. Define a means of distinguishing each object regardless of its form or history. Be alert to requirements that call for matching objects by attributes. Define an operation that is guaranteed to produce a unique result for each object, possibly attaching a symbol that is guaranteed unique. This means of identification may come from the outside, or it may be an arbitrary identifier created by and for the system, but it must correspond to the identity distinctions in the model. The model must define what it _means_ to be the same thing.

### Designing the Identity Operation

Each Entity must have an operational way of establishing its identity with another object - distinguishable even from another object with the same descriptive attributes. An identifying attribute must be guaranteed to be unique within the system however that system is defined - even if distributed, even when objects are archived.

## Value Objects

Many objects have no conceptual identity. These objects describe some characteristic of a thing.

Tracking the identity of Entities is essential, but attaching identity to other objects can hurt system performance, add analytical work, and muddle the model by making all objects look the same. 

Software design is a constant battle with complexity. We must make distinctions so that special handling is applied only where necessary.

However, if we think of this category of object as just the absence of identity, we haven't added much to our toolbox or vocabulary. In fact, these objects have characteristics of their own and their own significance to the model. _These are the objects that describe things_.

An object that represents a descriptive aspect of the domain with no conceptual identity is called a Value Object. Value objects are instantiated to represent elements of the design that we care about only for _what_ they are, not _who_ or _which_ they are.

When you care only about the attributes of an element of the model, classify it as a Value Object. Make it express the meaning of the attributes it conveys and give it related functionality. Treat the Value Object as immutable. Don't give it any identity and avoid the design complexities necessary to maintain Entities.

[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-4-Isolating-The-Domain) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-6-The-Lifecycle-Of-A-Domain-Object)