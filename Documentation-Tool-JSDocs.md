# Exploration Report: JavaScript Documentation Tool (JSDoc)

**Prepared by**  
**Anika Tasnim (AT)**  
**Busrana Alme (BA)**  
**Nourin Mahmuda Dina (ND)**

**July 2026**

---

# 1. Introduction

As part of our project development process, **we explored** **JSDoc**, a documentation tool for JavaScript, to understand how to effectively document our project's source code. Proper documentation plays an important role in software development by improving code readability, simplifying maintenance, and helping team members understand the functionality of different components.

Since **TransitHubJU** is being developed using **React (Vite)** for the frontend and **Express.js** for the backend, JSDoc provides a practical way to document functions, classes, modules of our frontend. This report summarizes the findings from **our exploration** and discusses how JSDoc can benefit our project.

---


# 2. Overview of JSDoc

JSDoc is the standard documentation tool for JavaScript. It allows developers to generate documentation automatically from specially formatted comments placed above functions, classes, methods, and modules.

JSDoc comments begin with `/**` and end with `*/`. The documentation generator reads these comments and creates organized documentation in HTML format.

JSDoc works well with modern JavaScript projects, including React and Node.js applications.

---

## 2.1 JSDoc Syntax

JSDoc comments begin with `/**` and end with `*/`. Every line of the comment usually starts with an asterisk (`*`), although this is optional.

The first sentence should briefly describe the purpose of the function or class. Additional paragraphs may provide more detailed explanations.

Special tags beginning with the `@` symbol are used to document parameters, return values, exceptions, authorship, version information, and other useful details.

---

## 2.2 Example of a JSDoc Comment

Below is an example of a documented function using JSDoc.

```javascript
/**
 * Calculates the estimated ride fare.
 *
 * This function calculates the fare based on the travelled distance
 * and the selected vehicle type.
 *
 * @param {number} distance - Total distance in kilometers.
 * @param {string} vehicleType - Selected vehicle category.
 * @returns {number} Estimated ride fare.
 */
function calculateFare(distance, vehicleType) {
    // Function implementation
}
```

---

# 3. Common JSDoc Tags

JSDoc supports many documentation tags. The most commonly used ones are:

- **@param** — Documents a function parameter.

- **@returns** — Documents the value returned by a function.

- **@typedef** — Defines a custom object type.

- **@property** — Documents properties inside an object.

- **@module** — Documents a JavaScript module.

- **@class** — Documents a class.

- **@constructor** — Documents a constructor.

- **@extends** — Indicates inheritance.

- **@throws** — Documents possible exceptions.

- **@example** — Provides example usage.

- **@see** — Adds references to related functions or modules.

- **@author** — Specifies the author.

- **@since** — Indicates the version when the feature was introduced.

- **@deprecated** — Marks deprecated functionality.

---

# 4. Markdown Support

JSDoc provides **limited Markdown support** within documentation comments. Basic formatting such as **bold text**, *italic text*, lists, inline code, and links is generally supported. However, more advanced GitHub Markdown features, such as headings and fenced code blocks, may not be rendered depending on the JSDoc template or version used.

**Image**

<img width="768" height="617" alt="Screenshot 2026-07-09 221249" src="https://github.com/user-attachments/assets/9c804c78-94ea-4707-928e-62def0325e0c" />

*Figure 1: Example of a JSDoc comment in Visual Studio Code*

# 5. Generating Documentation with JSDoc

JSDoc automatically generates HTML documentation from the source code comments.

The generated documentation includes:

- Functions
- Classes
- Modules
- Parameters
- Return values
- Examples
- Navigation between documented files

---

## 5.1 Steps to Use JSDoc

1. Install JSDoc using npm.

```bash
npm install --save-dev jsdoc
```

2. Generate documentation by running:

```bash
npx jsdoc src -r -d docs
```

3. The generated HTML documentation will be available inside the `docs` folder.

**Image**

<img width="366" height="215" alt="Screenshot 2026-07-09 224228" src="https://github.com/user-attachments/assets/0c600133-8d4e-4666-ab0f-ea2218dd89f2" />
<img width="673" height="52" alt="Screenshot 2026-07-09 224214" src="https://github.com/user-attachments/assets/f404922d-4f03-42c7-a4f8-1ff211fc82a8" />


*Figure 2: Generating documentation from the command line and the generated folder*

**Image**

<img width="1458" height="851" alt="Screenshot 2026-07-09 224341" src="https://github.com/user-attachments/assets/92024fef-9607-4ff8-80f4-78ad2ff44570" />


*Figure 3: The generated Documentation html*

---

# 6. Best Practices for Using JSDoc

During **our exploration**, **we identified** several best practices for writing effective JSDoc documentation.

- **Write clear descriptions:** Briefly explain what each function or class does.

- **Document all parameters:** Every function parameter should include its type and purpose.

- **Describe return values:** Clearly explain what a function returns.

- **Keep documentation updated:** Documentation should always reflect the current implementation.

- **Include examples when necessary:** Example usage helps other developers understand how to use a function correctly.

- **Be consistent:** Use the same documentation style throughout the entire project.

---

# 7. Why Use JSDoc for TransitHubJU?

For **TransitHubJU**, JSDoc offers several advantages.

### Improved Collaboration

Clear documentation makes it easier for team members to understand each other's code and contribute effectively.

### Better Code Readability

Developers can quickly understand the purpose of functions, components, and modules without reading the implementation line by line.

### Easier Maintenance

Well-documented code reduces the time required to debug, modify, and extend the application.

### Automatic Documentation Generation

JSDoc generates organized HTML documentation directly from source code comments, eliminating the need for separate documentation.

### IDE Support

Modern editors such as Visual Studio Code display JSDoc comments as tooltips and provide intelligent code suggestions, improving the overall development experience.

### Scalable Documentation

As TransitHubJU grows, JSDoc helps maintain consistent documentation across both the React frontend and Express backend.

---

# 8. Findings and Conclusion

JSDoc is a lightweight yet powerful documentation tool for JavaScript projects. It enables developers to document source code directly while automatically generating professional HTML documentation.

For **TransitHubJU**, JSDoc provides an effective solution for documenting React components, utility functions, backend APIs, middleware, and other project modules. Its seamless integration with modern development environments improves collaboration, readability, and long-term maintainability.

By incorporating JSDoc into our development workflow, the project will become easier to understand, maintain, and extend as new features are added in future development phases.