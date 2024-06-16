# Trendy Toys Internal Manifesto for Clean Code

## Development language : JavaScript

The "Trendy Toys" website is developed using JavaScript.

It is the language most mastered by the development team, which will be beneficial :
- to master the source code.
- to master the evolution of the source code base.
- to be more reactive in case of bugs or performance problems.
- to avoid security breaches.
- as well as the presence of a good global community.

## Programming paradigms : Using functional programming

* Functional programming is a declarative approach that is easy to comprehend. This enhances the application's readability and reduces the code's complexity.
* Functional programming uses functions as building blocks and a unit of work. The code's modularity and reusability are enhanced by using higher-order functions, composition, pipe, and chaining.
* Pure functions ensure that the code is testable and maintainable without any risk of modifying (mutating) or breaking the global state (no shared state).
* By using functors, we can safely chain functions that can be applied to any type of value without any mutation or side effects.

## UI pages and components : React JS

* React has excelled in managing displays with a pure, deterministic, and high-performance approach.
* It outlines simple and declarative ways of doing things like hooks, HOC, lazy, and Suspense to improve code readability and execution performance.

## Asynchronous code : Generators with async / await

* Generators are functions that generate sequences of values, not all at once, but per request (next()).
* Unlike standard functions, generators can suspend and resume their execution. 
* After a generator has generated a value, it suspends its execution without blocking the main thread and patiently waits for the next request.
* We can combine generators and promises or async/await to deal with asynchronous tasks with the simplicity of synchronous code.

## SAGE(S) Driven Design

SAGE(S) refers to Semantic, Accessible, Green, Easy, and Secure.

Semantic HTML structures content based on its meaning, not just its appearance. This leads to a cleaner, understandable, and maintainable code. 

Then, it makes it easier for search engines and assistive devices (Web accessibility tools) to understand the content of a webpage. Several models, including the Document Object Model (DOM), CSS Object Model (CSSOM), and the Accessibility Object Model (AOM), are created by the browser as it processes content. Assistive devices such as screen readers leverage the AOM to understand and interpret content. An AOM that is semantically rich can make a webpage more accessible than one that is confusing.

The aim of being accessible is to make the website, with its data and functions, accessible to anyone, regardless of their use or any difficulties they might encounter. 

To create sustainable, energy-efficient websites, we should follow these best practices:
* Optimize images to decrease file size.
* Minimize the use of videos.
* Avoid unnecessary animations.
* Use lazy loading for images and media.
* Configure web caching.
* Enhance site navigation to make it easier to locate information.
* Choose a green web host.

In order to make the code KISS-friendly, keep these strategies in mind:
* Reduce nesting and deep nesting (avoid callbacks, nest if/for/while).
* Self-documenting code (good names are more effective than lengthy descriptive comments).
* Adopt a declarative approach.
* Abstraction (hiding complexity).
* Composition (splitting long functions).
* Reusability (DRY: Don't Repeat Yourself).

In order to make the code secure, keep these strategies in mind:
* Accessing the DOM with React is a bad practice, regardless of the API used: dangerously SetInnerHTML , React.creatElement, useRef, createRef or findDOMNode.
* If using 'dangerouslySetInnerHTML' is the only option, it is imperative to sanitize the HTML string with DOMPurify.
* Sanitizing each URL used is a requirement.
* Validating input is required for data from all potentially unreliable sources, including frontend, backend, and even partners and suppliers.
* Purifying any JSON that React.createElement will directly use is necessary.
* It is crucial to sanitize any content assigned to innerHtml, outerHTML, write, and writeln.
* To detect vulnerable dependencies, run the 'npm audit' command frequently.
* The linter must be activated, set up properly, and used effectively.
* Defensive programming is a technique that helps to write code that is more resistant to bugs and vulnerabilities.
* Continually checking security issues is necessary.

## Architecture Decision Records (ADRs)

1. [ADR-001: Use Combined Architectural Patterns](#adr-001-use-combined-architectural-patterns)
2. [ADR-002: Automate Project Setup and Management](#adr-002-automate-project-setup-and-management)

---

### ADR-001: Use Combined Architectural Patterns

#### Status
Accepted

#### Context
Our frontend application requires a robust architecture to handle complex UI requirements, ensure maintainability, and promote reusability. We aim to combine several architectural patterns to achieve these goals.

#### Decision
We will use a combination of Atomic Design, Unidirectional Architecture (Redux), Hexagonal Architecture (Ports and Adapters), Onion Architecture, and Feature-Sliced Design.

#### Consequences
- **Positive:**
  - Promotes reusability and consistency through Atomic Design.
  - Ensures predictable state management with Unidirectional Architecture (Redux).
  - Decouples components and facilitates extensibility using Hexagonal Architecture.
  - Defines clear boundaries and enhances maintainability with Onion Architecture.
  - Organizes code by features, making it easier to manage and scale with Feature-Sliced Design.
- **Negative:**
  - Increases initial complexity and learning curve for new developers.
  - May require additional tooling and automation to manage boilerplate code.
  - Requires diligent adherence to architectural principles to avoid degradation.

#### Options Considered
1. **Traditional MVC:**
   - **Pros:** Simpler to set up, widely understood.
   - **Cons:** Less modular, harder to scale and maintain.
2. **Single Architecture Pattern:**
   - **Pros:** Simpler implementation.
   - **Cons:** Lacks the flexibility and benefits of a combined approach.

#### Rationale
The combined approach was chosen to leverage the strengths of each pattern, providing a robust and scalable architecture that meets the complex needs of our frontend application.

---

### ADR-002: Automate Project Setup and Management

#### Status
Accepted

#### Context
Given the complexity of our chosen architecture, manually setting up and managing the project can be error-prone and time-consuming. Automation can help streamline these processes.

#### Decision
We will use automation tools, such as a custom CLI or existing tools like Redux Toolkit, to streamline project setup and management.

#### Consequences
- **Positive:**
  - Reduces boilerplate code and repetitive tasks.
  - Ensures consistency across the project.
  - Accelerates development by providing predefined templates and configurations.
- **Negative:**
  - Initial setup of automation tools requires effort.
  - Maintenance of custom automation scripts or tools may introduce overhead.

#### Options Considered
1. **Manual Setup:**
   - **Pros:** Greater control over project configuration.
   - **Cons:** Time-consuming, prone to errors, inconsistent setups.
2. **Custom CLI:**
   - **Pros:** Tailored to our specific needs, highly customizable.
   - **Cons:** Requires development and maintenance effort.
3. **Existing Tools (e.g., Redux Toolkit):**
   - **Pros:** Well-supported, reduces initial setup effort.
   - **Cons:** May not cover all specific requirements.

#### Rationale
Automation tools will help mitigate some trade-offs associated with our combined architecture by streamlining development processes, reducing boilerplate code, and ensuring consistency.