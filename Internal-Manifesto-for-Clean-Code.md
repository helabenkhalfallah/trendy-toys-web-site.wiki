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

To ensure clarity, readability, and maintainability in our project, it is crucial to follow consistent coding conventions. Below are the recommended practices for JavaScript, TypeScript, and React, with specific naming conventions for services, components, pages, and events.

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

By following these conventions, we can maintain a consistent, readable, and maintainable codebase across JavaScript, TypeScript, and React projects.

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

#### Lazy evaluation

When rendering child components, prefer using the component or children prop versions. Avoid invoking child components as functions.

:white_check_mark: **Do**: 
```
function Page({ user, children }) {
  return (
    <Layout>
      {children}
    </Layout>
  );
}

<Page user={currentUser}>
    <Comments />
</Page>
``` 

:red_circle: **Don't**: 

```
// {
//   type: Page,
//   props: {
//     children: Comments() // Always runs!
//   }
// }
<Page>
  {Comments()}
</Page>
``` 

> If we called Comments() as a function, it would execute immediately.
But if we pass a React element, we don’t execute Comments ourselves at all.
This lets React decide when and whether to call it.

More information can be found [here](https://overreacted.io/react-as-a-ui-runtime/#lazyEvaluation).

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

## W3C Compliance Checklist

### Doctype Declaration
- Ensure the HTML document begins with a proper doctype declaration: `<!DOCTYPE html>`.

> In [HTML](https://developer.mozilla.org/en-US/docs/Glossary/HTML), the doctype is the required "<!DOCTYPE html>" preamble found at the top of all documents. Its sole purpose is to prevent a [browser](https://developer.mozilla.org/en-US/docs/Glossary/Browser) from switching into so-called ["quirks mode"](https://developer.mozilla.org/en-US/docs/Web/HTML/Quirks_Mode_and_Standards_Mode) when rendering a document; that is, the "<!DOCTYPE html>" doctype ensures that the browser makes a best-effort attempt at following the relevant specifications, rather than using a different rendering mode that is incompatible with some specifications.

### HTML Structure
- Use the correct HTML structure, including `<html>`, `<head>`, and `<body>` tags.

### Character Encoding
- Specify the character encoding for the document: `<meta charset="UTF-8">`.

### Title Element
- Ensure each page has a unique and descriptive `<title>` element.

### Meta Description
- Provide a meta description for search engines: `<meta name="description" content="The page description here">`.

### Responsive Design
- Use the viewport meta tag to ensure the site is mobile-friendly: `<meta name="viewport" content="width=device-width, initial-scale=1.0">`.
- Never use `maximum-scale`, `minimum-scale`, `user-scalable=no`.
- Ensure the site is fully responsive and works on various screen sizes and orientations.
- Use media queries to adapt layouts for different devices.

### Semantic HTML

- Each element in HTML falls into zero or more categories that group elements with similar characteristics together. These categories are important for understanding what constitutes valid markup in HTML: 

<img width="800" alt="image" src="https://upload.wikimedia.org/wikipedia/commons/9/93/HTML_element_content_categories.png">

- Use semantic HTML elements to structure the content meaningfully, such as `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, and `<footer>`.

<img width="400" alt="image" src="https://github.com/helabenkhalfallah/trendy-toys-web-site/assets/1331451/a962ce62-ae05-4b2b-88c7-3d16c51ea2fb">

<img width="400" alt="image" src="https://github.com/helabenkhalfallah/trendy-toys-web-site/assets/1331451/4c5d940b-3dee-4cb4-a330-847e7920e63a">

When you have doubts, you can refer to MDN or HTML specification documentation:
- [MDN Element Technical Summary](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/textarea#technical_summary).
- [HTML Element Specification](https://html.spec.whatwg.org/multipage/input.html#the-input-element).

### Headings
- Use headings (`<h1>` to `<h6>`) to create a logical document structure. Avoid skipping heading levels.

### Sections and Articles
- Use `<section>` to define sections in the document. Each section should be thematically grouped.
- Use `<article>` for self-contained content that can be independently distributed or reused (e.g., blog posts, news articles).

If you have any doubts, you can refer to this documentation:
- [MDN Section](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/section).
- [MDN Article](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/article).
- [HTML Element Flow Chart](https://i.sstatic.net/8Ruyj.png).

### Lists
- Use `<ul>` for unordered lists and `<ol>` for ordered lists.
- Ensure list items (`<li>`) are used correctly within the list elements.

### Tables
- Use `<table>`, `<thead>`, `<tbody>`, and `<tfoot>` elements for tabular data. Provide `<th>` elements for headers.

### Scripts and Styles
- Include external scripts and stylesheets using `<link>` for CSS and `<script>` for JavaScript, placed appropriately.

### CSS Best Practices
- Use external stylesheets for CSS and avoid inline styles.

### Valid HTML
- Ensure the HTML is valid by using a validator such as the [W3C Markup Validation Service](https://validator.w3.org/) or [NU Validator](https://validator.w3.org/nu/).

By following these checklists, we can ensure that the web application is both accessible to all users and compliant with web standards, improving its overall quality and user experience.

***

## A11Y Checklist

To ensure accessibility during the design and development process, make sure to consider the following tips:

* Use semantic HTML
* Add labels to form elements
* Write descriptive links
* Text alternatives for images
* Alternatives for audio content, videos and presentations
* Make all functionality work with a keyboard
* Keep pinch and zoom alive
* Give people enough time to read and use content (animation duration and delay)
* Use contrasting colors
* **Use ARIA only if necessary**

### Semantic HTML

Use semantic HTML elements (e.g., `<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`, `<article>`) to structure content meaningfully.

### ARIA Roles and Attributes

- Use ARIA roles and attributes to enhance accessibility **where needed, but don't overuse them**.

> Rule #1: Don’t use ARIA, use native HTML instead: If you can use a native HTML element [[HTML51](https://www.w3.org/TR/using-aria/#bib-html51)] or attribute with the semantics and behavior you require already built in, instead of re-purposing an element and adding an ARIA role, state or property to make it accessible, then do so.

```js
// DONT
<h2 role=tab>heading tab</h2>

// DO
<div role=tab><h2>heading tab</h2></div>

// DONT
<button role=presentation>press me</button>
<button aria-hidden="true">press me</button>

// DONT
<div role="button">Click Me</div>

// DO
<button>Click Me</button>

// DONT
<span role="button" tabindex="1">Submit</span>

// DO
<span role="button" tabindex="0">Submit</span>

// DONT
<div aria-hidden="true"><button>Submit</button></div>

// DO
<div><button>Submit</button></div>

// DO
<label for="password">Password</label>
<input type="password" id="password">
```

- Ensure ARIA labels (`aria-label`, `aria-labelledby`, `aria-describedby`) provide meaningful information.

```js
<img class="fox" alt="What does the fox say?" src="https://upload.wikimedia.org/wikipedia/commons/3/39/Toicon-icon-fandom-howl.svg">

<img role="img" class="fox" alt="What does the fox say?" src="https://upload.wikimedia.org/wikipedia/commons/3/39/Toicon-icon-fandom-howl.svg">

<img role="img" class="fox" aria-label="What does the fox say?" src="https://upload.wikimedia.org/wikipedia/commons/3/39/Toicon-icon-fandom-howl.svg">

<p id="caption1" class="visually-hidden">What does the fox say?</p>
<img role="img" aria-labelledby="caption1" class="fox" src="https://upload.wikimedia.org/wikipedia/commons/3/39/Toicon-icon-fandom-howl.svg">
```

- [Accessible SVGs](https://www.smashingmagazine.com/2021/05/accessible-svg-patterns-comparison/).
- [WAI-ARIA 1.2 Cheat Sheet](https://www.digitala11y.com/wai-aria-1-1-cheat-sheet/).

### Keyboard Accessibility

- Ensure all interactive elements (e.g., links, buttons, form controls) are accessible via keyboard.
- Use logical tab order and manage focus with `tabindex` and JavaScript (e.g., `focus()`).

> You don’t need to manually set tab order for every page or view on a website or web app. Not only is this extra, unnecessary work that is difficult to maintain, it may deviate from someone’s expected or desired way to navigate. This results an annoying, confusing, and potentially inaccessible experience. [REF](https://www.a11yproject.com/posts/how-to-use-the-tabindex-attribute/).

![Setting a manual tab order](https://www.a11yproject.com/img/posts/how-to-use-the-tabindex-attribute/manual-tab-order.png)

![Making non-interactive elements focusable](https://www.a11yproject.com/img/posts/how-to-use-the-tabindex-attribute/non-interactive-interactive.png)

### Form Accessibility

- Use `<label>` elements for all form inputs and ensure they are properly associated using the `for` attribute.

> Whenever possible, use the label element to associate text with form elements explicitly. The for attribute of the label must exactly match the id of the form control.[Labeling Controls](https://www.w3.org/WAI/tutorials/forms/labels/).

```
<label for="firstname">First name:</label>
<input type="text" name="firstname" id="firstname"><br>

<input type="checkbox" name="subscribe" id="subscribe">
<label for="subscribe">Subscribe to newsletter</label>

// Hiding the label element
<label for="search" class="visuallyhidden">Search: </label>
<input type="text" name="search" id="search">
<button type="submit">Search</button>
```

- Provide descriptive placeholders and ensure forms are navigable and usable with a keyboard.

### Images

- Provide alternative text (`alt` attribute) for all images.
- Use descriptive text that conveys the purpose or content of the image.

```
<p>
  <img src="phone.png" alt="Telephone:"> 0123 456 7890
</p>
<p>
  <img src="fax.png" alt="Fax:"> 0123 456 7891
</p>
```

### Color Contrast

- Ensure sufficient color contrast between text and background (use tools like the [WebAIM](https://chromewebstore.google.com/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh) Contrast Checker).
- Avoid using color as the sole means of conveying information.

### Text Resizing

- Ensure text can be resized up to 200% without loss of content or functionality.
- Use relative units (e.g., `em`, `rem`) for font sizes.

### Media Accessibility

- Provide captions and transcripts for all video and audio content.
- Ensure media controls are keyboard accessible.

[Making Audio and Video Media Accessible](https://www.w3.org/WAI/media/av/).

### Link Text

- Use descriptive link text that makes sense out of context (avoid "click here" or "read more").
- Ensure links are distinguishable (e.g., underline or different color).

### Headings and Landmarks

- Use headings (`<h1>` to `<h6>`) to create a clear structure and hierarchy.
- Use landmarks (e.g., `<header>`, `<nav>`, `<main>`, `<footer>`) to help users navigate the content.
- Use appropriate heading levels (`<h1>` to `<h6>`) and avoid skipping levels.

### Focus Management

- Ensure a visible focus indicator is present for all interactive elements.
- Manage focus order and ensure focus moves to new content dynamically added to the page.

### Error Messages

- Provide clear and specific error messages for form validation.
- Ensure error messages are programmatically associated with the corresponding form fields.

### ARIA Live Regions

- Use ARIA live regions (e.g., `aria-live="polite"`) to announce dynamic content updates.
- Ensure important updates are conveyed to assistive technologies.

### Skip Navigation Links

- Provide a "skip to content" link at the top of different pages to allow users to bypass repetitive navigation.

### Responsive Design

- Ensure that the site is fully responsive and works on various screen sizes and orientations.
- Use media queries to adapt layouts for different devices.
- Never use `maximum-scale`, `minimum-scale`, `user-scalable=no`.

> Warning: Usage of user-scalable=no can cause accessibility issues to users with visual impairments such as low vision. [WCAG](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Understanding_WCAG/Perceivable#guideline_1.4_make_it_easier_for_users_to_see_and_hear_content_including_separating_foreground_from_background) requires a minimum of 2× scaling; however, the best practice is to enable a 5× zoom.

### Keyboard Shortcuts

- Implement and document keyboard shortcuts for common actions if applicable.
- Ensure shortcuts do not conflict with existing browser or assistive technology shortcuts.

### Language Attributes

- Specify the primary language of each page using the `lang` attribute on the `<html>` element.
- Use the `lang` attribute to identify any changes in language within the page content.

### Accessible Documentation

- Provide clear and accessible documentation for any custom components or widgets.
- Ensure users understand how to use interactive elements and provide examples where necessary.

### Test with Assistive Technologies

- Regularly test the site with screen readers (e.g., NVDA, JAWS, VoiceOver).
- Use automated accessibility testing tools (e.g., [Axe](https://chromewebstore.google.com/detail/axe-devtools-web-accessib/lhdoppojpmngadmnindnejefpokejbdd), [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)) to identify and fix issues, and [WAVE](https://chromewebstore.google.com/detail/wave-evaluation-tool/jbbplnpkjmmeebjpijfedlgcdilocofh).

### Continuous Monitoring

- Regularly audit the website for accessibility issues.
- Stay updated with the latest accessibility standards and best practices.

### Other Accessibility Checklists
- [A11y Project](https://www.a11yproject.com/checklist/).
- [Web Accessibility Checklist](https://www.webaccessibilitychecklist.com/).

***

## Performance Checklist for React Web Applications

### Lazy-First

The “Lazy-First” pattern is a strategy that prioritizes the asynchronous and on-demand loading of critical resources such as images and JavaScript. This approach ensures that the main thread remains unblocked, enabling it to promptly respond to user interactions.

#### Import On Visibility

Load resources only when they become visible on the screen.

**Example: Using react-lazy-load-image-component**

```javascript
import React from 'react';
import { LazyLoadImage } from 'react-lazy-load-image-component';

const MyComponent = () => (
  <div>
    <LazyLoadImage
      alt="example"
      height={200}
      src="example.jpg" 
      width={200} 
    />
    <span>Image will load when visible</span>
  </div>
);

export default MyComponent;
```

#### Import On Interaction

Load resources when a user interaction occurs that requires them.

**Example: Dynamic imports on button click**

```javascript
import React, { useState, Suspense } from 'react';

const LazyComponent = React.lazy(() => import('./LazyComponent'));

function MyComponent() {
  const [load, setLoad] = useState(false);

  return (
    <div>
      <button onClick={() => setLoad(true)}>Load</button>
      {load && (
        <Suspense fallback={<span>Loading...</span>}>
          <LazyComponent />
        </Suspense>
      )}
    </div>
  );
}

export default MyComponent;
```

#### Dynamic Import

Use the dynamic `import()` syntax in JavaScript to load modules on-demand:

```javascript
button.addEventListener('click', event => {
  import('./myLibrary.js')
    .then(module => {
      // Use the imported module
    })
    .catch(error => {
      // Handle the error
      console.error("Error loading module: ", error);
    });
});
```

#### Bundle Splitting

Split your code into multiple bundles or chunks that can be loaded on demand or in parallel.

**Example: Using React.lazy for bundle splitting**

```javascript
import React, { Suspense } from 'react';

const ComponentA = React.lazy(() => import('./ComponentA'));
const ComponentB = React.lazy(() => import('./ComponentB'));

function MyComponent() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <ComponentA />
      <ComponentB />
    </Suspense>
  );
}

export default MyComponent;
```

#### Route Based Splitting

Split your code based on the routes of your application. This way, code for a particular route or view is only loaded when the user navigates to that route.

**Example: Using React.lazy with React Router**

```javascript
import React, { Suspense, lazy } from 'react';
import { BrowserRouter as Router, Route, Switch } from 'react-router-dom';

const Home = lazy(() => import('./routes/Home'));
const About = lazy(() => import('./routes/About'));

const App = () => (
  <Router>
    <Suspense fallback={<div>Loading...</div>}>
      <Switch>
        <Route exact path="/" component={Home}/>
        <Route path="/about" component={About}/>
      </Switch>
    </Suspense>
  </Router>
);

export default App;
```

#### List Virtualization

Only render the items in a list that are currently visible, improving performance for large lists.

**Example: Using react-window for list virtualization**

```javascript
import React from 'react';
import { FixedSizeList as List } from 'react-window';

const MyComponent = () => (
  <List
    height={150}
    itemCount={1000}
    itemSize={35}
    width={300}
  >
    {({ index, style }) => (
      <div style={style}>Row {index}</div>
    )}
  </List>
);

export default MyComponent;
```

### Small is Better

When it comes to web performance, smaller is indeed better. This applies to:

- **Critical Resources**: Smaller file sizes mean faster load times and a better user experience.
- **DOM Nodes**: A smaller DOM tree results in faster rendering and less memory usage.
- **npm Dependencies**: Smaller npm packages reduce the size of your application bundle, leading to faster load times.

#### Image Optimization

Images, including SVGs, should be optimized before use. The WebP format is recommended as it provides superior compression for images on the web.

#### Reducing DOM Nodes

Techniques such as pagination and “load more” buttons can be used to limit the number of DOM nodes that need to be rendered at once.

#### Analyzing npm Package Size

Before adding an npm package, analyze its size with tools like Bundlephobia.

#### Tree Shaking

Tree shaking is a method of optimizing your application by eliminating unused code. Prefer libraries that support modular exports to enable tree shaking.

### Modern is More Efficient

Modernizing your technical stack and keeping npm dependencies up-to-date is crucial for maintaining an efficient and performant application.

#### Webpack 4 to Webpack 5

Transitioning from Webpack 4 to Webpack 5 can lead to significant improvements in build performance.

#### babel/polyfill to core-js

Babel/polyfill has been deprecated in favor of directly including core-js and regenerator-runtime.

#### React 16 to React 18

Upgrading from React 16 to React 18 introduces concurrent mode, automatic batching, and transitions for smoother user interfaces.

Regular updates bring new features and performance improvements, but thoroughly test your application after each update to avoid breaking changes.

### Adaptive Serving

Adaptive Serving adjusts the delivery of resources based on the user’s network conditions and device capabilities.

- [Adaptive Loading - Improving web performance on low-end devices](https://addyosmani.com/blog/adaptive-loading/).
- [Adaptive Serving using JavaScript and the Network Information API](https://addyosmani.com/blog/adaptive-serving/).
- [Connection-Aware Components](https://mxb.dev/blog/connection-aware-components/).
- [Capabilities](https://web.dev/learn/pwa/capabilities).
- [react-adaptive-hooks](https://github.com/GoogleChromeLabs/react-adaptive-hooks).
- [Sophisticated Adaptive Loading Strategies](https://medium.com/@roderickhsiao/sophisticated-adaptive-loading-strategies-7118341fcf91).
- [Serving Adaptive Components Using the Network Information API](https://dev.to/vorillaz/serving-adaptive-components-using-the-network-information-api-lbo).
- [Adaptive serving based on network quality](https://web.dev/articles/adaptive-serving-based-on-network-quality).

<img width="800" alt="image" src="https://addyosmani.com/assets/images/4z66d75fid8fje27lp2y.png">

#### Network Information API

```javascript
// https://developer.mozilla.org/en-US/docs/Web/API/Network_Information_API
if ('connection' in navigator) {
    const connection = navigator.connection;
    console.log(`Effective network type: ${connection.effectiveType}`);
    console.log(`Downlink speed: ${connection.downlink}Mb/s`);
}

// https://mxb.dev/blog/connection-aware-components/
switch(connectionType) {
    case '4g':
        return <Video src={videoSrc} />

    case '3g':
        return <Image src={imageSrc.hires} alt={alt} />

    default:
        return <Image src={imageSrc.lowres} alt={alt} />
}


// We can use the connection.onchange event listener to monitor for connection changes
function onConnectionChange() {
    const { rtt, downlink, effectiveType,  saveData } = navigator.connection;

    console.log(`Effective network connection type: ${effectiveType}`);
    console.log(`Downlink Speed/bandwidth estimate: ${downlink}Mb/s`);
    console.log(`Round-trip time estimate: ${rtt}ms`);
    console.log(`Data-saver mode on/requested: ${saveData}`);
}

navigator.connection.addEventListener('change', onConnectionChange)
```

#### Reduced Data Usage Mode

```javascript
if ('connection' in navigator) {
  const connection = navigator.connection;
  if (connection.saveData) {
    console.log('User has enabled data saver mode');
  }
}
```

#### Device Capabilities

Detect device capabilities using APIs like the `hardwareConcurrency` or `deviceMemory`:

```javascript
// https://developer.mozilla.org/en-US/docs/Web/API/Navigator/hardwareConcurrency
const numCores = navigator.hardwareConcurrency;
console.log(`Number of CPU cores: ${numCores}`);

// https://www.builder.io/blog/web-apis-smooth-resource-intensive-apps
const concurrency = navigator.hardwareConcurrency;
let quality;
if (concurrency < 2) {
  quality = 'low';
} else if (concurrency < 4) {
  quality = 'normal';
} else {
  quality = 'high';
}

const memory = navigator.deviceMemory;
let textureQuality;
if (memory < 2) {
  textureQuality = 'low';
} else if (memory < 4) {
  textureQuality = 'normal';
} else {
  textureQuality = 'high';
}
```

#### Using the srcset Attribute

```html
<img srcset="small.jpg 500w,
             medium.jpg 1000w,
             large.jpg 1500w"
     sizes="(max-width: 600px) 500px,
            (max-width: 900px) 1000px,
            1500px"
     src="fallback.jpg"
     alt="example">
```

### Other Tips

#### React’s useTransition Hook

React’s useTransition hook is part of the Concurrent Mode API, allowing smoother transitions in your app.

#### Algorithm Optimization

Optimize algorithms to reduce computational complexity and improve performance.

#### Choosing the Right Data Structure

Select the most efficient data structure for your application's needs.

#### Prefetching

Load data or resources in advance, anticipating future requests.

#### Preloading

Load resources that will be needed in the current navigation to improve performance.

#### Compression (Gzip or Brotli)

Use compression algorithms like Gzip or Brotli to reduce file sizes and improve load times.

#### Define a Performance Budget

First, you need to define a performance budget for your bundle size. This could be a specific size limit (e.g., 200KB gzipped) that you don’t want your JavaScript bundle to exceed.

#### Use a Bundle Analyzer

You can use a tool like `webpack-bundle-analyzer` to visualize the size of your webpack output files. This can help you understand what’s contributing to the size of your bundle.

**Example: Adding webpack-bundle-analyzer to webpack.config.js**

```javascript
// webpack.config.js
const BundleAnalyzerPlugin = require('webpack-bundle-analyzer').BundleAnalyzerPlugin;

module.exports = {
  //...
  plugins: [
    new BundleAnalyzerPlugin()
  ]
}
```

#### Add a Check in Your CI Pipeline

You can add a step in your CI pipeline that checks the size of your bundle. If the size exceeds your performance budget, you can fail the build. This prevents PRs that would violate your performance budget from being merged.

**Example: GitHub Actions workflow for checking bundle size**
```yaml
# .github/workflows/main.yml
name: Check Bundle Size
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v2
    - name: Use Node.js
      uses: actions/setup-node@v1
      with:
        node-version: '14'
    - name: Install Dependencies
      run: npm ci
    - name: Build
      run: npm run build
    - name: Check Bundle Size
      run: |
        SIZE=$(gzip -c build/static/js/*.js | wc -c)
        MAX_SIZE=200000 # 200KB
        if [ $SIZE -gt $MAX_SIZE ]; then
          echo "Bundle size ($SIZE bytes) is over the performance budget ($MAX_SIZE bytes)."
          exit 1
```

***

## Security Checklist for React Applications

By default, React prevents data from being treated as code (data-binding in React is performed safely). For example, it does not allow the execution of dynamic HTML code (the HTML code will be displayed as a string), helping us avoid Cross-Site Scripting (XSS) issues. However, certain practices can lead to dangerous XSS vulnerabilities:

- Using `dangerouslySetInnerHTML`.
- Using `innerHtml` or `outerHtml`.
- Using risky external URLs.

Before delivering the code, it is highly recommended to verify this minimal checklist:

- The use of these React capabilities is prohibited: `findDOMNode`, `createElement`, `createFactory`, and `cloneElement`.
- The use of `innerHtml`, `outerHtml`, `write`, or `writeln` is prohibited and can be replaced with `innerText`.
- The use of `<script>`, `<iframe>`, `<object>`, or `<embed>` should be handled with caution.
- React capabilities `useRef` and `createRef` should not be used with `innerHtml` or `outerHtml`.
- The HTML string provided to `dangerouslySetInnerHTML` must be mandatorily purified using [DOMPurify](https://www.npmjs.com/package/dompurify) (e.g., `DOMPurify.sanitize(htmlData)`).
- The use of `dangerouslySetInnerHTML` should be minimal and limited to data received from the backend to avoid security issues.
- URLs and links (`href` or `src`) must be mandatorily sanitized. [Example of a URL sanitizer](https://github.com/angular/angular/blob/main/packages/core/src/sanitization/url_sanitizer.ts#L39).
- The use of `javascript:` or `data:` is prohibited. Example: `<a href="javascript: alert(1)">`.
- The use of `JSON.stringify` should be done with caution to avoid dynamic vulnerability injection.
- Verification and securing of input fields (`input`, `textarea`, etc.) is very important, especially if the information entered will be sent to the backend.
- The use of LocalStorage, Session, and Cookie should be with caution (no data, sensitive or not, should be saved in the Frontend without the client's consent).
- It is prohibited to leave or store sensitive data (even mocks) in the Frontend or to log sensitive data in the console.
- Is the code defensive (thinking of the worst-case scenario: null, undefined, wrong type, etc.)?
- It is highly recommended to limit the use of external and internal `npm` modules to those recommended by the Core team. Ask for the Core team's advice if you wish to use a new module.
- It is highly recommended to follow updates made on the Frontend core to avoid obsolescence and vulnerability risks.
- Do not rely solely on the Frontend for everything: Security, Business Rules, Rendering, Performance, etc. (it is easy to bypass the Frontend with a simple "inspect" or "spy" on requests).

For further reading and resources on web security, refer to:
- [OWASP Top 10 Web Application Security Risks](https://owasp.org/www-project-top-ten/)
- [Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html#html-sanitization)
- [Pragmatic Web Security / Articles](https://pragmaticwebsecurity.com/articles)
- [Pragmatic Web Security / Conferences](https://pragmaticwebsecurity.com/talks)
- [Avoiding XSS in React applications](https://pragmaticwebsecurity.com/files/cheatsheets/reactxss.pdf)
- [Secure data storage in the browser](https://pragmaticwebsecurity.com/files/cheatsheets/browsersecrets.pdf)
- [deepscan Rules](https://deepscan.io/rules/)
- [bearer Rules](https://docs.bearer.com/reference/rules/?lang-jsts=javascript)
- [CWE Top 25 Most Dangerous Software Weaknesses](https://cwe.mitre.org/top25/archive/2023/2023_top25_list.html)

Additionally, recommended books:
- [Security for Web Developers: Using JavaScript, HTML, and CSS](https://www.amazon.com/Security-Web-Developers-Using-JavaScript/dp/1491928646)
- [Web Application Security: Exploitation and Countermeasures for Modern Web Applications](https://www.amazon.com/Web-Application-Security-Exploitation-Countermeasures/dp/1492053112)

***

## Ensuring Browser Compatibility

Ensuring that the web application runs smoothly across different browsers and their versions is crucial. Here are some practices and tools to help ensure browser compatibility:

- **Use core-js**: core-js is a modular standard library for JavaScript, which includes polyfills for ECMAScript up to 2022. Install core-js and import it at the entry point of the application using `import 'core-js/stable';` and `import 'regenerator-runtime/runtime';`.

- **Check Compatibility with caniuse**: caniuse provides up-to-date browser support tables for front-end web technologies. Visit [caniuse.com](https://caniuse.com) and search for the feature you want to use. Review the tables to ensure the feature is supported in the browsers you need to support.

- **Use MDN Web Docs**: MDN Web Docs is a comprehensive resource for web development documentation, including detailed compatibility tables. Visit [developer.mozilla.org](https://developer.mozilla.org), look up any web API or feature, and check the browser compatibility section at the bottom of the page.

- **Automated Testing**: Use tools like Selenium or Cypress to automate testing across different browsers.

- **Cross-Browser Testing Services**: Services like BrowserStack or Sauce Labs allow you to test your application on a wide range of browsers and devices.

By following these practices and utilizing these tools, we can ensure that the web application remains compatible across various browsers and their versions, providing a consistent experience for all users.
