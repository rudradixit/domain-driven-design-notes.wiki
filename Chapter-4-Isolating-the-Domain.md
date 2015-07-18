In an object-oriented program, UI, database, and other support code often gets written directly into the business objects. Additional business logic is embedded in the behavior of UI widgets and database scripts. This happens because it is the easiest way to make things work, in the short run.

When the domain-related code is diffused through such a large amount of other code, it becomes extremely difficult to see and to reason about. Superficial changes to the UI can actually change business logic. To change a business rule may require meticulous tracing of UI code, database code, or other program elements. Implementing coherent, model-driven objects becomes impractical. Automated testing is awkward. With all the technologies and logic involved in each activity, a program must be kept very simple or it becomes impossible to understand.

Creating programs that can handle very complex tasks calls for separation of concerns, allowing concentration on different parts of the design in isolation. At the same time, the intricate interactions within the system must be maintained in spite of the separation.

There are all sorts of ways a software system might be divided, but through experience and convention, the industry has converged on Layered Architectures.

The value of layers is that each specializes in a particular aspect of a computer program.

* User Interface (or Presentation Layer) - Showing information to the user and interpreting commands.
* Application Layer - Defines the jobs the software is supposed to do and directs the expressive domain objects to work out problems.
* Domain Layer (or Model Layer) - Represents concepts of the business, information about the business situation, and business rules. _This layer is the heart of business software_.
* Infrastructure Layer - Provides generic technical capabilities that support the higher layers.

Partition a complex program into layers. Develop a design within each layer that is cohesive and that depends only on the layers below. Follow standard architectural patterns to provide loose coupling to the layers above. Concentrate all the code related to the domain model in one layer and isolate it from the user interface, application, and infrastructure code. The domain objects, free of the responsibility of displaying themselves, storing themselves, managing application tasks, and so forth, can be focused on expressing the domain model. This allows a model to evolve to be rich enough and clear enough to capture essential business knowledge and put it to work.



[Previous](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-3-Binding-Model-and-Implementation) | [Next](https://github.com/rudradixit/domain-driven-design-notes/wiki/Chapter-5-A-Model-Expressed-In-Software)