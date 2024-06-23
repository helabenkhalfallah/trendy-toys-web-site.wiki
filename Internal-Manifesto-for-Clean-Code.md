# Trendy Toys Internal Manifesto for Clean Code

## Development Language: JavaScript

The "Trendy Toys" website is developed using JavaScript. It is the language most mastered by the development team, which will be beneficial:
- To master the source code.
- To master the evolution of the source code base.
- To be more reactive in case of bugs or performance problems.
- To avoid security breaches.
- As well as the presence of a good global community.

## Programming Paradigms: Using Functional Programming

* Functional programming is a declarative approach that is easy to comprehend. This enhances the application's readability and reduces the code's complexity.
* Functional programming uses functions as building blocks and a unit of work. The code's modularity and reusability are enhanced by using higher-order functions, composition, pipe, and chaining.
* Pure functions ensure that the code is testable and maintainable without any risk of modifying (mutating) or breaking the global state (no shared state).
* By using functors, we can safely chain functions that can be applied to any type of value without any mutation or side effects.

## UI Pages and Components: React JS

* React has excelled in managing displays with a pure, deterministic, and high-performance approach.
* It outlines simple and declarative ways of doing things like hooks, HOC, lazy, and Suspense to improve code readability and execution performance.

## Asynchronous Code: Generators with Async/Await

* Generators are functions that generate sequences of values, not all at once, but per request (next()).
* Unlike standard functions, generators can suspend and resume their execution.
* After a generator has generated a value, it suspends its execution without blocking the main thread and patiently waits for the next request.
* We can combine generators and promises or async/await to deal with asynchronous tasks with the simplicity of synchronous code.

## SAGE(S) Driven Design

SAGE(S) refers to Semantic, Accessible, Green, Easy, and Secure.

Semantic HTML structures content based on its meaning, not just its appearance. This leads to cleaner, understandable, and maintainable code. 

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
* Accessing the DOM with React is a bad practice, regardless of the API used: dangerously SetInnerHTML, React.createElement, useRef, createRef, or findDOMNode.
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

---

## Coding Conventions for JavaScript, TypeScript, and React

To ensure clarity, readability, and maintainability in your projects, it is crucial to follow consistent coding conventions. Below are the recommended practices for JavaScript, TypeScript, and React, with specific naming conventions for services, components, pages, and events.

### JavaScript
1. **Use `const` and `let`**:
   - **Explanation**: `const` is for values that do not change, and `let` is for variables that can be reassigned. Avoid `var` to prevent scope issues.
   ```javascript
   const MAX_USERS = 100; // constant value
   let userName = "John"; // variable value
   ```

2. **Strict Mode**:
   - **Explanation**: Enabling strict mode helps catch common coding errors and "unsafe" actions such as defining global variables.
   ```javascript
   "use strict";
   function myFunction() {
     // code
   }
   ```

3. **Function Expressions**:
   - **Explanation**: Use arrow functions for shorter syntax and lexical `this` binding.
   ```javascript
   const add = (a, b) => a + b;
   ```

4. **Naming Conventions**:
   - **Explanation**: Consistency in naming improves code readability and maintainability.
   - **Variables/Functions**: camelCase
     ```javascript
     let userAge = 25;
     function getUserAge() { return userAge; }
     ```
   - **Classes**: PascalCase
     ```javascript
     class UserProfile {
       constructor(name) { this.name = name; }
     }
     ```

### TypeScript
1. **Type Annotations**:
   - **Explanation**: Provide type annotations for function arguments and return values to ensure type safety.
   ```typescript
   function greet(name: string): string {
     return `Hello, ${name}`;
   }
   ```

2. **Interfaces**:
   - **Explanation**: Prefer interfaces over type aliases for defining object shapes.
   ```typescript
   interface User {
     name: string;
     age: number;
   }
   ```

3. **Avoid `any`**:
   - **Explanation**: Using `any` defeats the purpose of TypeScript's type safety.
   ```typescript
   let data: any; // Avoid this
   let userData: User; // Prefer this
   ```

4. **Strict Null Checks**:
   - **Explanation**: Enable strict null checks to prevent null or undefined errors.
   ```typescript
   let nullableString: string | null = null;
   ```

### React
1. **Component Naming**: PascalCase
   - **Explanation**: Use PascalCase for React components to distinguish them from regular HTML tags.
   - **Component Prefixes**: Functional Name + Technical Name (e.g., `UserList`, `ProductTable`, `DashboardView`)
   ```jsx
   const UserProfile = ({ name }) => {
     return <div>{name}</div>;
   };
   ```

2. **JSX Syntax**:
   - **Explanation**: Always use JSX syntax for defining React components.
   ```jsx
   return <h1>Hello, world!</h1>;
   ```

3. **Props and State**:
   - **Explanation**: Destructure props and state for cleaner code.
   ```jsx
   const Greeting = ({ name }) => {
     const [message, setMessage] = useState("Hello");
     return <h1>{message}, {name}</h1>;
   };
   ```

4. **Hooks**:
   - **Explanation**: Prefer functional components with hooks over class components for simplicity and readability.
   ```jsx
   const Counter = () => {
     const [count, setCount] = useState(0);
     return <button onClick={() => setCount(count + 1)}>{count}</button>;
   };
   ```

5. **Use `prop-types` or TypeScript**:
   - **Explanation**: Validate props using `prop-types` or TypeScript interfaces to ensure type safety.
   ```jsx
   import PropTypes from 'prop-types';

   const Greeting = ({ name }) => <h1>Hello, {name}</h1>;

   Greeting.propTypes = {
     name: PropTypes.string.isRequired,
   };

   export default Greeting;
   ```

### Naming Conventions
- **Classes/Components**: PascalCase
  ```jsx
  class UserProfile { }
  const UserProfile = () => { }
  ```
- **Variables/Functions**: camelCase
  ```javascript
  let userName;
  function getUserName() { }
  ```
- **Constants**: UPPER_CASE
  ```javascript
  const MAX_USERS = 100;
  ```
- **Files/Modules**: kebab-case
  ```text
  user-profile.js
  ```

### Specific Naming Conventions
1. **HTTP Services**:
   - **Explanation**: Prefix with `Service` and use PascalCase.
   ```javascript
   class UserService {
     getUser() {
       // code
     }
   }
   ```

2. **Components**:
   - **Explanation**: Prefix with functional name and technical name (e.g., `UserList`, `ProductTable`).
   ```jsx
   const UserList = () => {
     return <div>User List</div>;
   };
   ```

3. **Pages**:
   - **Explanation**: Suffix with `Page` and use PascalCase.
   ```jsx
   const HomePage = () => {
     return <div>Home Page</div>;
   };
   ```

4. **Component Events**:
   - **Explanation**: Use `on` + target + action (e.g., `onSubmitClicked`, `onItemSelected`).
   ```jsx
   const UserList = () => {
     const handleItemSelected = () => {
       // code
     };

     return <div onClick={handleItemSelected}>User List</div>;
   };
   ```

### Import Order
To maintain a clean and organized structure in our code, follow this import order:

1. **Standard Library Imports**: Import built-in Node.js modules.
   ```javascript
   import fs from 'fs';
   import path from 'path';
   ```

2. **Third-Party Library Imports**: Import npm packages.
   ```javascript
   import React from 'react';
   import lodash from 'lodash';
   ```

3. **Alias Imports**: Import modules using path aliases.
   ```javascript
   import { myHelperFunction } from '@helpers/myHelperFunction';
   ```

4. **Absolute Imports**: Import project-specific modules using absolute paths.
   ```javascript
   import { calculateTotal } from 'utils/calculateTotal';
   ```

5. **Relative Imports**: Import local modules using relative paths.
   ```javascript
   import { myLocalFunction } from './myLocalFunction';
   ```

By following these conventions, we can maintain a consistent, readable, and maintainable codebase across your JavaScript, TypeScript, and React projects.

***

## React Development Checklist

### Architectural Guidelines
- **Use Atomic Design**: Decompose UI into small, focused, and reusable components following Atomic Design principles.
- **Respect Recommended Architecture**: Adhere to the project's architecture guidelines for consistency and maintainability.

### Best Practices
- **Follow Naming Conventions**: Ensure consistent naming for components, variables, and files.
- **Follow Recommended Import Order**: Standard libraries, third-party libraries, alias imports, absolute imports, and relative imports.
- **Verify Tool Installation**: Ensure all essential tools (eslint, prettier, jest, etc.) are installed and configured correctly.
- **Prefer Functional Components**: Use functional components instead of class components for simplicity and readability.
- **Maximize Stateless Components**: Use state sparingly and prefer stateless components whenever possible.
- **Pure Components**: Ensure components are pure, with props as read-only and side effects handled outside the component.
- **Side Effects**: Move all code with side effects (e.g., Ajax calls) out of render methods.

### Performance Optimization
- **State Localization**: Prefer good design and localize states over default use of `useMemo` or `memo`.
- **Memoize Functions**: Use `useCallback` to memoize functions and avoid unnecessary re-renders.
- **Lazy Loading**: Implement lazy routes and lazy loading for conditional and heavy components to improve performance.
- **Avoid Prop-Drilling**: Use context or state management libraries to avoid prop-drilling.

### DOM and Security
- **Avoid Imperative DOM API**: Do not use imperative DOM APIs; if needed, use `useRef`.
- **Sanitize Dynamic HTML**: Purify dynamic HTML strings when using `dangerouslySetInnerHTML`.
- **Avoid Deprecated Methods**: Do not use deprecated React methods. Always use the latest recommended approaches.

### Testing and Debugging
- **Component Testing**: Write UI tests, W3C validation tests, and accessibility (a11y) tests for each component.
- **Use DevTools**: Leverage React DevTools for debugging and performance profiling.
- **Error Boundaries**: Set up error boundaries to gracefully handle component errors and display fallback UI.

### Code Reusability
- **HOC or Hooks**: Use Higher-Order Components (HOC) or hooks to reuse common logic.

### Timers and Event Listeners
- **Use Effect Cleanup**: Place `setTimeout`, `setInterval`, and `addEventListener` inside `useEffect` and ensure cleanup is performed.

***

## W3C checklist

Writing semantic HTML means using HTML elements to structure content based on the meaning of each element, not its appearance.

### Examples of Non-Semantic Elements:
- `<div>` and `<span>` - they do not provide any information about the content.

### Examples of Semantic Elements:
- `<form>`, `<table>`, and `<article>` - these clearly describe the content.

### Headings
Headings should not be used to reduce or increase the font size of text; each level has a well-defined semantic role.

Elements `<h1>` to `<h4>` represent different heading levels in a document: `<h1>` is the most important and `<h4>` is the least important.

It is recommended to avoid skipping heading levels: always start with `<h1>`, then `<h2>`, and so on. It is also recommended to have only one `<h1>` title on a page.

People using screen readers often navigate by heading levels to quickly determine the content of the page. Therefore, it is important not to skip a heading level.

Check the heading hierarchy using the HeadingMaps extension (available in Envinstall).

### Appropriate HTML5 Elements

* Use appropriate HTML5 elements such as `<section>` and `<article>` to define sections and self-contained content.
* Use the `<nav>` element to wrap navigation links.
* Use `<header>` for introductory content or navigational links.
* Use `<footer>` for footer content, such as contact information, links, or copyrights.
* Use the `<main>` element to encapsulate the primary content of your webpage.
* Use the `<form>` element for forms and ensure each input has a corresponding `<label>`.
* Use `<ul>` for unordered lists and `<ol>` for ordered lists.
* Use the `<figure>` element to encapsulate images with captions.

Enhance accessibility using ARIA roles and attributes where appropriate.

