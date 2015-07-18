# Disclaimer

These are my notes based on excerpts from the book. My goal is to use this as a quick check when I want to consult some topic covered in the book.

If you haven't read the book, stop right now and buy the [book](http://www.amazon.com/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215/ref=sr_1_1?s=books&ie=UTF8&qid=1437184397&sr=1-1&keywords=domain+driven+design&pebp=1437184404643&perid=0DZ7170D622B2HGXA01G). 

All excerpts below were extracted from the book and belong to the author.

# Domain Driven Design - Eric Evans

## Putting the Domain Model to Work

Every software program relates to some activity or interest of its user. That subject area to which the user applies the program is the _domain_ of the software. Some domains involve the physical world: the domain of an airline-booking program involves real people getting on real aircraft. Some domains are intangible: the domain of an accounting program is money and finance.

A model is a selectively simplified and consciously structured form of knowledge. A domain model is not a particular diagram: it is the idea that the diagram is intended to convey. It is not just the knowledge in a domain expert's head; _it is a rigorously organized and selective abstraction of that knowledge_.

### The Utility of a Model in Domain-Driven Design

* The model and the heart of the design shape each other.
* The model is the backbone of a language used by all team members.
* The model is distilled knowledge.

### The Heart of Software

The heart of software is its ability to solve domain-related problems for its user. Developers have to steep themselves in the domain to build up knowledge of the business.

Yet these are not priorities on most software projects. Technical people enjoy quantifiable problems that exercise their technical skills. Complexity in the heart of software has to be tackled head-on. To do otherwise is to risk irrelevance. Leaders within a team who understand the centrality of the domain can put their software project back on course when development of a model that reflects deep understanding gets lost in the shuffle.

## Chapter 1 - Crunching Knowledge

### Ingredients of Effective Modeling

1. _Binding the model and the implementation_. Prototypes.
2. _Cultivating a language based on the model_. As the project proceeded, any of us could take terms straight out of the model, organize them into sentences consistent with the structure of the model, and be unambiguously understood without translation.
3. _Developing a knowledge-rich model_. The objects had behavior and enforced rules. The model wasn't just a data schema; it was integral to solving a complex problem.
4. _Distilling the model_. Important concepts were added to the model as it became more complete, but equally important, concepts were dropped when they didn't prove useful or central.
5. _Brainstorming and experimenting_. The language, combined with sketches and brainstorming attitude, turned our discussions into laboratories of the model, in which hundreds of experimental variations could be exercised, tried, and judged.

It is the creativity of brainstorming and massive experimentation, leveraged through a model-based language and disciplined by the feedback loop through implementation, that make possible to find a knowledge-rich model and distill it.

### Knowledge Crunching

Effective domain modelers are knowledge crunchers. They take a torrent of information and probe for the relevant trickle. They try one organizing idea after another, searching for the simple view that makes sense of the mass. Success comes in an emerging set of abstract concepts that makes sense of all the detail. This distillation is a rigorous expression of the particular knowledge that has been found most relevant.

Early versions or prototypes feed experience back into the team and change interpretations.

Good programmers will naturally start to abstract and develop a model that can do more work. But when this happens only in a technical setting, without collaboration with domain experts, the concepts are naive. That shallowness of knowledge produces software that does a basic job but lacks a deep connection to the domain expert's way of thinking.

The constant refinement of the domain model forces the developers to learn the important principles of the business they are assisting, rather than to produce functions mechanically.

These models are never perfect; they evolve. They must be practical and useful in making sense of the domain. Thy must be rigorous enough to make the application simple to implement and understand.

### Continuous Learning

_When we set out to write software, we never know enough_. Domains that seem less technically daunting can be deceiving: we don't realize how much we don't know. This ignorance leads us to make false assumptions.

Highly productive teams grow their knowledge consciously, practicing _continuous learning_. For developers, this means improving technical knowledge, along with general domain modeling skills. But it also includes serious learning about the specific domain they are working in.