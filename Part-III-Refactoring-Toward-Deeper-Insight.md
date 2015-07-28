[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-6-The-Lifecycle-Of-A-Domain-Object) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-9-Making-Implicit-Concepts-Explicit)

Success developing useful models comes down to three points.

1. Sophisticated domain models are achievable and worth the trouble.
1. They are seldom developed except through an iterative process of refactoring, including close involvement of the domain experts with developers interested in learning about the domain.
1. They may call for sophisticated design skills to implement and to use effectively.

### Levels of Refactoring

Refactoring is the redesign of software in ways that do not change its functionality. Rather than making elaborate up-front design decisions, developers take code through a continuous series of small, discrete design changes, each leaving existing functionality unchanged while making the design more flexible or easier to understand. A suite of automated unit tests allows relatively safe experimentation with the code. The process frees the developers from the need to look far ahead. 

The catalog in _Refactoring_ (Fowler 1999) covers most of the micro-refactorings that come up regularly. Each is motivated primarily be some problem that can be observed in the code itself. By contrast, domain models are transformed in such a range of ways as new insights emerge that a comprehensive catalog would be impossible to compile.

### Deep Models

A deep model provides a lucid expression of the primary concerns of the domain experts and their most relevant knowledge while it sloughs off the superficial aspects of the domain.

[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-6-The-Lifecycle-Of-A-Domain-Object) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-9-Making-Implicit-Concepts-Explicit)