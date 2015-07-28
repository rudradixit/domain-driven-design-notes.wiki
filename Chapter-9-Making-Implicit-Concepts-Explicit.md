[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Part-III-Refactoring-Toward-Deeper-Insight) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-10-Supple-Design)

Many transformations of domain models and the corresponding code happen when developers recognize a concept that has been hinted at in discussion or present implicitly in the design, and they then represent it explicitly in the model with one or more objects or relationships.

### Digging Out Concepts

Developers have to sensitize themselves to the hints that reveal lurking implicit concepts, and sometimes they have to proactively search them out. Most such discoveries come from listening to the language of the team, scrutinizing awkwardness in the design and seeming contradictions in the statements of experts, mining the literature of the domain, and doing lots and lots of experimentation.

### Listen to Language

Listen to the language the domain experts use. Are there terms that succinctly state something complicated? Are they correcting your word choice? Do the puzzled looks on their faces go away when you use a particular phrase? These are the hints of a concept that might benefit the model.

The Ubiquitous Language is made up of the vocabulary that pervades speech, documents, model diagrams, and even code. If a term is absent from the design, it is an opportunity to improve the model and design by including it.

### Scrutinize Awkwardness

The concept you need is not always floating on the surface, emerging in conversation or documents. You may have to dig and invent. The place to dig is the most awkward part of your design. The place where procedures are doing complicated things that are hard to explain. The place where every new requirement seems to add complexity.

### Contemplate Contradictions

Different domain experts see things different ways based on their experience and needs. Even the same person provides information that is logically inconsistent after careful analysis. Such pesky contradictions, which we encounter all the time when digging into program requirements, can be great clues to deeper models. Some are just variations in terminology or are based on misunderstanding. But there is a residue where two factual statements by experts seem to contradict.

### Read the Book

Even with ample support from domain experts, it pays to look at the literature to get a grasp of the theory of the field. Most businesses do not have models refined to the level of accounting or finance, but in many there have been thinkers in the fiel who have organized and abstracted the common practices of the business.

### Try, Try Again

Experimentation is the way to learn what works and doesn't. Trying to avoid missteps in design will result in a lower quality result because it will be based on less experience. And it can easily take longer than a series of quick experiments.

### Explicit Constraints

Factoring the constraint into its own method allows us to give it an intention-revealing name that makes the constraint explicit in our design. It is now a named thing we can discuss. This approach also gives the constraint room. A more complex rule might easily produce a method longer than its caller. This way, the caller stays simple and focused on its task while the constraint can grow in complexity if need be.

Here are some warnings that a constraint is distorting the design of its host object:

1. Evaluating a constraint requires data that does not otherwise fit the object's definition.
1. Related rules appear in multiple objects, forcing duplication or inheritance between objects that are not otherwise a family.
1. A lot of design and requirements conversation revolves around the constraints, but in the implementation, they are hidden away in procedural code.

### Processes as Domain Objects

A Service is one way of expressing such a process explicitly, while still encapsulating the extremely complex algorithms.

When there is more than one way to carry out a process, another approach is to make the algorithm itself, or some key part of it, an object in its own right. The choice between processes becomes a choice between these objects, each of which represents a different Strategy.

The key to distinguishing a process that ought to be made explicit from one that should be hidden is simple: Is this something the domain experts talk about, or is it just part of the mechanism of the computer program?

### Specification

Business rules often do not fit the responsibility of any of the obvious Entities or Value Objects, and their variety and combinations can overwhelm the basic meaning of the domain object. But moving the rules out of the domain layer is even worse, since the domain code no longer expresses the model.

Logic programming provides the concept of separate, combinable, rule objects called "predicates", but full implementation of this concept with objects is cumbersome. It is also so general that it doesn't communicate intent as much as more specialized designs.

A Specification states a constraint on the state of another object, which may or may not be present. It has multiple uses, but one that conveys the most basic concept is that a Specification can test any object to see if it satisfies the specified criteria.

Create explicit predicate-like Value Objects for specialized purposes. A Specification is a predicate that determines if an object does or does not satisfy some criteria.

Much of the value of Specification is that it unifies application functionality that may seem quite different. We might need to specify the state of an object for one or more of these three purposes.

1. _Validation_ - To validate an object to see if it fulfills some need or is ready for some purpose.
1. _Selection_ - To select an object from a collection (as in the case of querying for overdue invoices).
1. _Building_ - To specify the creation of a new object to fit some need.



[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Part-III-Refactoring-Toward-Deeper-Insight) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-10-Supple-Design)