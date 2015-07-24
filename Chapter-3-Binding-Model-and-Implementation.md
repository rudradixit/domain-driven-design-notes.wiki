[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-2-Communication-and-the-Use-of-Language) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-4-Isolating-the-Domain)

Models come in many varieties and serve many roles, even those restricted to the context of a software development project. Domain-driven design calls for a model that doesn't just aid early analysis but is the very foundation of the design.

### Model-Driven Design

If the design, or some central part of it, does not map to the domain model, that model is of little value, and the correctness of the software is suspect. At the same time, complex mappings between models and design functions are difficult to understand and, in practice, impossible to maintain as the design changes. A deadly divide opens between analysis and design so that insight gained in each of those activities does not feed into the other.

Model-driven design discards the dichotomy of analysis model and design to search out a single model that serves both purposes.

Design a portion of the software to reflect the domain model in a very literal way, so that mapping is obvious. Revisit the model and modify it to be implemented more naturally in software, even as you seek to make it reflect deeper insight into the domain. Demand a single model that serves both purposes well, in addition to supporting a robust ubiquitous language.

Draw from the model the terminology used in the design and the basic assignment of responsibilities. The code becomes an expression of the model, so a change to the code may be a change to the model. Its effect must ripple through the rest of the project's activities accordingly.

### Hands-On Modelers

If the people who write the code do not feel responsible for the model, or don't understand how to make the model work for an application, then the model has nothing to do with the software. If developers don't realize that changing code changes the model, then their refactoring will weaken the model rather than strengthen it. Meanwhile, when a modeler is separated from the implementation process, he or she never acquires, or quickly loses, a feel for the constraints of implementation. The basic constraint of Model-Driven Design - that the model supports an effective implementation and abstracts key domain knowledge - is half-gone, and the resulting models will be impractical. Finally, the knowledge and skills of experienced designers won't be transferred to other developers if the division of labor prevents the kind of collaboration that conveys the subtleties of coding a Model-Driven Design.

[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-2-Communication-and-the-Use-of-Language) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-4-Isolating-the-Domain)