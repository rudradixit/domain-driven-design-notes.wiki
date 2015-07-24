[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-1---Crunching-Knowledge) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-3-Binding-Model-and-Implementation)

A domain model can be the core of a common language for a software project. The model is a set of concepts built up in the heads of people on the project, with terms and relationships that reflect domain insight. These terms and interrelationships provide the semantics of a language that is tailored to the domain while being precise enough for technical development. This is a crucial cord that weaves the model into development activity and binds it with the code.

### Ubiquitous Language

On a project without a common language, developers need to translate for domain experts. Domain experts translate between developers and still other domain experts. Developers even translate for each other. Translation muddle model concepts, which leads to destructive refactoring of code.

A project faces serious problems when its language is fractured. The terminology of day-to-day discussions is disconnected from the terminology embedded in the code. And even the same person uses different language in speech and in writing, so that the most incisive expressions of the domain often emerge in a transient form that is never captured in the code or even in writing. 

Translation blunts communication and makes knowledge crunching anemic.

With a conscious effort by the team, the domain model can provide the backbone for that common language, while connecting team communication to the software implementation. That language can be ubiquitous in the team's work.

Use the model as the backbone of a language. Commit the team to exercising that language relentlessly in all communication within the team and in the code. Use the same language in diagrams, writing, and especially speech.

### Modeling Out Loud

Play with the model as you talk about the system. Describe scenarios out loud using the elements and interactions of the model, combining concepts in ways allowed by the model. Find easier ways to say what you need to say, and then take those new ideas back down to the diagrams and code.

### One Team, One Language

If sophisticated domain experts don't understand the model, there is something wrong with the model. The developers and domain experts can informally test the model by walking through scenarios, using the model objects step-by-step.

### Documents and Diagrams

Some people are naturally visual, and diagrams help people grasp certain kinds of information.

Sketch a diagram of three to five objects central to the issue at hand, and everyone can stay focused. A diagram can be changed as people try different thought experiments, and the sketch will take on some fluidity of spoken words, a true part of the discussion.

Diagrams are a means of communication and explanation, and they facilitate brainstorming. They serve these ends best if they are minimal. Comprehensive diagrams of the entire object model fail to communicate or explain; they overwhelm the reader with detail and lack meaning.

Carefully selected and constructed diagrams can serve to focus attention and aid navigation if they are not obscured by a compulsion to represent the model or design completely.

### Written Design Documents

Documents should complement code and speech. The greatest value of a design document is to explain the concepts of the model, help in navigating the detail of the code, and perhaps give some insight into the model's intended style of use.

A document must be involved in project activities.

### Explanatory Models

One model should underlie implementation, design, and team communication. Having separate models for these separate purposes poses a hazard.

There is no need for explanatory models to be object models, and its generally best if they are not.

[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-1---Crunching-Knowledge) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-3-Binding-Model-and-Implementation)