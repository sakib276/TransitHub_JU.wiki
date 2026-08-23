# JavaScript Coding Standard

## Prepared By

- **Anika Aktar (AK)**
- **Nazmus Sakib (NS)**
- **Sayma Tasnim (ST)**

## 1. Naming Conventions

### 1.1 Variables, Functions, Instances & Objects

Avoid single letter names. Be descriptive with your naming. Use **lowerCamelCase** when naming variables, objects, functions, and instances.

```js
// Good Practice
let busArrivalTime = '10:45 AM';

function getRouteDetails() {
  // function body
}

// Bad Practice
let b = '10:45 AM'; // Single letter, no meaning

function get_route_details() { // Uses underscores instead of camelCase
  // function body
}
```

**ESLint Rule:** eslint: [id-length](https://eslint.org/docs/rules/id-length),  [camelcase](https://eslint.org/docs/rules/camelcase)
### 1.2 Class and Constructors

Use **PascalCase** only when naming constructors or classes.

```js
// Good Practice
class BusRoute {
  constructor(routeName) {
    this.routeName = routeName;
  }
}

// Bad Practice
class busRoute { // Starts with lowercase
  constructor(routeName) {
    this.routeName = routeName;
  }
}
```

**ESLint Rule:** eslint: [new-cap](https://eslint.org/docs/rules/new-cap)

### 1.3 Constants

Constant names use **CONSTANT_CASE**: all uppercase letters, with words separated by underscores. There is no reason for a constant to be named with a trailing underscore, since private static properties can be replaced by (implicitly private) module locals.

```js
// Good Practice
const MAX_SEAT_CAPACITY = 40;
const API_BASE_URL = 'https://google.com/api';

// Bad Practice
const maxSeatCapacity = 40; // Not uppercase
const API_BASE_URL_ = 'https://google.com/api'; // Unnecessary trailing underscore
```

### 1.4 Enum

Enum names are written in **UpperCamelCase**, similar to classes, and should generally be singular nouns. Individual items within the enum are named in **CONSTANT_CASE**.

```js
// Good Practice
const BusStatus = {
  ON_TIME: 'ON_TIME',
  DELAYED: 'DELAYED',
  CANCELLED: 'CANCELLED',
};

// Bad Practice
const busStatuses = { // Plural, lowercase name
  onTime: 'ON_TIME', // Items not in CONSTANT_CASE
  delayed: 'DELAYED',
};
```

### 1.5 Booleans

Boolean variable names must start with `is`, `has`, or `should`. This removes ambiguity about the variable's type and purpose when reading code.

```js
// Good Practice
let isDelayed = false;
let hasArrived = true;
let shouldNotify = true;

// Bad Practice
let delayed = false; // Ambiguous — could be read as a noun or event
let flag = true; // No indication of what it represents
```

---

## 2. Layout Conventions

### 2.1 Indentation

Use soft tabs (space character) set to 2 spaces.

```js
// Good Practice
function fetchSchedule() {
  if (isDelayed) {
    console.log('Bus is delayed');
  }
}

// Bad Practice
function fetchSchedule() {
    if (isDelayed) {
        console.log('Bus is delayed'); // Indented with 4 spaces
    }
}
```

**ESLint Rule:**  eslint: [indent](https://eslint.org/docs/rules/indent)

### 2.2 Space Before Leading Brace

Place 1 space before the leading brace.

```js
// Good Practice
function getStop() {
  return currentStop;
}

// Bad Practice
function getStop(){ // No space before brace
  return currentStop;
}
```

**ESLint Rule:** eslint: [space-before-blocks](https://eslint.org/docs/rules/space-before-blocks)

### 2.3 Spaces for Conditional Statements

Place 1 space before the opening parenthesis in control statements (`if`, `while`, etc.). Place no space between the argument list and the function name in function calls and declarations.

```js
// Good Practice
if (isDelayed) {
  notifyPassengers();
}

getRouteDetails(routeId);

// Bad Practice
if(isDelayed) { // Missing space before (
  notifyPassengers (); // Extra space before argument list
}
```

**ESLint Rule:** eslint: [keyword-spacing](https://eslint.org/docs/rules/keyword-spacing)

### 2.4 Spacing

Spaces should be used between operators and after commas.

```js
// Good Practice
let totalStops = a + b;

function calculateFare(distance, rate) {
  return distance * rate;
}

// Bad Practice
let totalStops=a+b; // No spaces around operators

function calculateFare(distance,rate){ // No space after comma
  return distance*rate;
}
```

**ESLint Rule:** eslint: [space-infix-ops](https://v4.eslint.style/rules/default/space-infix-ops),  [comma-spacing](http://eslint.org/docs/latest/rules/comma-spacing)

### 2.5 Curly Brackets

Always use curly braces `{}` for functions, if-else statements, and loops, even when the body contains only one statement.

```js
// Good Practice
if (isDelayed) {
  notifyPassengers();
}

for (let i = 0; i < stops.length; i++) {
  console.log(stops[i]);
}

// Bad Practice
if (isDelayed) notifyPassengers(); // Missing braces

for (let i = 0; i < stops.length; i++) console.log(stops[i]); // Missing braces
```

**ESLint Rule:** eslint: [brace-style](https://v4.eslint.style/rules/default/brace-style),  [curly](http://eslint.org/docs/latest/rules/curly)

### 2.6 Blank Lines

Do not use multiple blank lines to pad your code.

```js
// Good Practice
function init() {
  loadRoutes();
}

function start() {
  renderMap();
}

// Bad Practice
function init() {
  loadRoutes();
}



function start() { // Multiple blank lines above
  renderMap();
}
```

**ESLint Rule:**  eslint: [no-multiple-empty-lines](https://eslint.org/docs/rules/no-multiple-empty-lines)

---

## 3. Member Order

Class members **must follow a fixed order** to improve readability and make classes easier to navigate.

<strong>Order:</strong>

1. Static properties
2. Instance properties
3. Constructor
4. Static methods
5. Public methods
6. Private methods (prefixed with `_`)

```js
// Good Practice
class Bus {
  // Static properties
  static maxCapacity = 40;

  // Instance properties
  routeName;
  status;

  // Constructor
  constructor(routeName) {
    this.routeName = routeName;
    this.status = 'ON_TIME';
  }

  // Static methods
  static getMaxCapacity() {
    return Bus.maxCapacity;
  }

  // Public methods
  updateStatus(status) {
    this.status = status;
  }

  // Private methods
  _validateStatus(status) {
    // validation logic
  }
}

// Bad Practice
class Bus {
  constructor(routeName) {
    this.routeName = routeName;
  }

  static maxCapacity = 40; // Static property placed after constructor

  _validateStatus(status) { // Private method placed before public method
    // validation logic
  }

  updateStatus(status) {
    this.status = status;
  }
}
```

---

## 4. Comments

### 4.1 Single Line Comments

Use `//` for single line comments. Place single line comments on a newline above the subject of the comment. Put an empty line before the comment unless it's on the first line of a block.

```js
// Good Practice
function init() {
  // Load routes from the server before rendering the map
  loadRoutes();
}

// Bad Practice
function init() {
  loadRoutes(); // Comment placed inline after unrelated setup, no spacing
}
```

**ESLint Rule:** eslint: [space-comment](https://v4.eslint.style/rules/default/space-comment)

### 4.2 Multi-line Comments

Use `/** ... */` for multiline comments.

```js
// Good Practice
/**
 * Calculates the fare for a given distance.
 * Applies discount if applicable.
 */
function calculateFare(distance) {
  // function body
}

// Bad Practice
/*
this comment doesn't follow the correct formatting
missing asterisk alignment
*/
function calculateFare(distance) {
  // function body
}
```

**ESLint Rule:** eslint: [multiline-comment](https://eslint.org/docs/latest/rules/multiline-comment-style)

### 4.3 JSDoc Comments

All **public functions, classes, and methods** should include **JSDoc comments** that describe their purpose, parameters, and return value. This improves code readability, maintainability, and IDE support.

```js
// Good Practice
/**
 * Calculates the fare for a given distance.
 *
 * @param {number} distance - The distance travelled in kilometers.
 * @returns {number} The calculated fare.
 */
function calculateFare(distance) {
  return distance * 5;
}

// Bad Practice
/**
 * Calculates fare.
 * Missing parameter and return descriptions.
 */
function calculateFare(distance) {
  return distance * 5;
}
```

**ESLint Rule:**  eslint: [eslint-plugin-jsdoc](https://eslint.org/docs/latest/rules/require-jsdoc)

---

## 5. File, Folder and Branch Naming

Consistent file and folder naming makes the codebase easier to navigate and maintain, regardless of which developer created the files.

**Rules**

- All the Branch name should be in format **feature/lower letters in kabab-case**.
- All filenames must use **kebab-case** (lowercase letters with hyphens).
- Do not use **spaces**, **uppercase letters**, or **underscores** in filenames.
- Name each file after its primary export (one main export per file).
- Test files should mirror the source filename and end with **.test.js**.

```text
// Good Practice
feature/update-vehicle-status
route-service.js
route-service.test.js
bus-schedule-card.js

// Bad Practice
Update-Vehicle-Status  // Uppercase letters without feature description
RouteService.js       // Uppercase letters
route_service.js      // Underscores instead of hyphens
Bus Schedule Card.js  // Spaces
```

---

## 6. Comparison of Different Coding Standards

| Standard | Description | Strengths | Limitations |
|-----------|-------------|-----------|-------------|
| Google JavaScript Style Guide | A comprehensive style guide developed by Google for large-scale JavaScript applications. | • Well-documented and consistent<br>• Suitable for enterprise projects<br>• Encourages readable and maintainable code<br>• Covers naming, formatting, documentation, and project structure | • Focuses on guidelines rather than automatic enforcement<br>• Some rules require additional ESLint configuration to enforce |
| Airbnb JavaScript Style Guide | One of the most popular community-maintained JavaScript style guides based on modern ES6+ practices. | • Excellent support for modern JavaScript features<br>• Strong emphasis on readability and best practices<br>• Large community support and frequent updates<br>• Easy to integrate with ESLint | • Contains a large number of rules, which may be overwhelming for beginners<br>• Can be restrictive for small academic projects |
| StandardJS | A minimalistic JavaScript coding standard with zero configuration. | • No configuration required<br>• Very easy to adopt<br>• Automatically handles many formatting decisions<br>• Good for small projects and rapid development | • Limited customization<br>• Developers cannot easily enable or disable specific rules<br>• Less suitable when project-specific conventions are required |
| ESLint | A highly configurable static code analysis tool that enforces coding standards through customizable rules and plugins. | • Fully customizable rule set<br>• Supports ES6+, modules, async/await, and modern syntax<br>• Large ecosystem of plugins (JSDoc, security, naming, import order, etc.)<br>• Automatic fixing using eslint --fix<br>• Can implement rules from Google, Airbnb, or custom standards | • Initial configuration requires some effort<br>• Beginners may need time to understand rule configuration |

---
## 7. Why Selecting ESLint?

The primary reasons for choosing ESLint are:

1. **Customizable Rule Set**

   - The project requires custom naming conventions, class member ordering, JSDoc comments, file naming conventions, and formatting rules.
   - ESLint allows these rules to be enabled, modified, or extended according to project requirements.

2. **Automatic Error Detection**

   - ESLint detects coding standard violations during development before the code reaches production.
   - This reduces review time and improves overall code quality.

3. **Automatic Code Formatting**

   - Using `eslint --fix`, many formatting issues such as spacing, indentation, and brace style are corrected automatically, reducing manual effort.

4. **Plugin Ecosystem**

   - Plugins such as `eslint-plugin-jsdoc`, `eslint-plugin-sort-class-members`, `eslint-plugin-check-file`, and `@typescript-eslint` allow the project to enforce advanced coding conventions beyond basic syntax checking.

5. **IDE Integration**

   - ESLint integrates seamlessly with editors such as **Visual Studio Code**, providing real-time feedback while developers write code.

---

## 8. Integrating ESLint into the Project

Follow these steps to integrate ESLint and enforce the standards above.

### Step 1: Install ESLint

Install ESLint as a development dependency:

```bash
npm install eslint --save-dev
```

### Step 2: Install the Plugins

```bash
npm install eslint-plugin-jsdoc eslint-plugin-sort-class-members eslint-plugin-check-file --save-dev
```

### Step 3: Create ESLint Configuration

Initialize the config:

```bash
npm init @eslint/config
```

You'll be asked a series of questions—select the options that match this project (module type, environment, style guide, etc.). This will create an `eslint.config.mjs` file.

### Step 4: Add Your Rules

Update `eslint.config.mjs` with the project's rules, for example:

```js
// eslint.config.mjs
import jsdoc from 'eslint-plugin-jsdoc';

export default [
  {
    ignores: ['node_modules/**'],
  },
  {
    plugins: {
      jsdoc,
    },
    rules: {
      camelcase: 'error',
      'new-cap': 'error',
      indent: ['error', 2],
      'space-before-blocks': 'error',
      'keyword-spacing': 'error',
      'space-infix-ops': 'error',
      'comma-spacing': 'error',
      'brace-style': 'error',
      curly: 'error',
      'no-multiple-empty-lines': ['error', { max: 1 }],
      'spaced-comment': ['error', 'always'],
      'jsdoc/require-jsdoc': 'error',
    },
  },
];
```

### Step 5: Add Scripts to `package.json`

```json
{
  "scripts": {
    "test": "...",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix"
  }
}
```

### Step 6: Run ESLint

To check the project:

```bash
npm run lint   # eslint check
npm run docs      # jsdoc html generate (docs/index.html)

```

Example output:

```text
route-service.js
  8:5   error  Missing JSDoc comment
  15:3  error  Expected spaces around operator
  18:5  error  Missing curly braces

3 problems
```

### Step 7: Automatically Fix Problems

```bash
npm run lint:fix
```

ESLint automatically fixes:

- indentation
- spacing
- commas
- semicolons (if configured)
- quote style
- brace style

Some issues (like missing JSDoc comments or incorrect file names) must still be fixed manually.

### Step 8: Install the VS Code Extension

- Open Extensions (`Ctrl+Shift+X`)
- Search **ESLint**
- Install the extension published by Microsoft

Now VS Code will:

- underline errors while you type
- suggest fixes
- automatically fix issues on save

---

## 9. References

1. https://github.com/airbnb/javascript
2. https://google.github.io/styleguide/jsguide.html
3. https://developer.mozilla.org/en-US/docs/Web/JavaScript
4. https://www.jscripters.com/jquery-disadvantages-and-advantages/
5. https://www.franciscomoretti.com/blog/the-pros-and-cons-of-using-eslint#pros-of-using-eslint