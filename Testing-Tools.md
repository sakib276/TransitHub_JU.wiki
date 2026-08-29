# TransitHub_JU — Testing Tools
# 1. Overview
Testing is an important part of the TransitHub_JU development process. The project contains a React/Vite frontend and a Node.js/Express backend, so different testing approaches are required to verify individual functions, frontend components, backend APIs, and complete user workflows.
TransitHub_JU uses the following testing and automation tools:
Testing Level	Tool	Purpose
Unit Testing	Vitest	Tests individual functions and modules
Frontend Component Testing	Vitest + React Testing Library	Tests React components and user interactions
Backend Integration Testing	Vitest + Supertest	Tests Express APIs and backend integration
End-to-End Testing	Playwright	Tests complete workflows through a browser
Continuous Integration	GitHub Actions	Automatically runs tests, linting, and builds
Overall Testing Flow
```text
                    TransitHub\_JU
                         |
              +----------+----------+
              |                     |
          Frontend                Backend
        React + Vite          Node.js + Express
              |                     |
              v                     v
       Vitest + RTL          Vitest + Supertest
              |                     |
              +----------+----------+
                         |
                         v
                    Playwright
                  E2E Testing
                         |
                         v
                  GitHub Actions
                   CI Automation
```
---
# 2. Testing Tools 
## 2.1 Vitest - Unit Testing tool
### 2.1.1 Introduction
Vitest is the main testing framework selected for TransitHub_JU.
It is used for unit testing and can also act as the test runner for frontend component tests and backend API integration tests.
Vitest was selected because TransitHub_JU uses React with Vite. It provides a consistent testing environment across the project.
### 2.1.2 Why We Selected Vitest
The main reasons for selecting Vitest are:  
Native integration with Vite  
Fast test execution  
Simple configuration  
Built-in assertions    
Mocking support  
Code coverage support  
Watch mode  
React Testing Library support  
Node.js backend testing  
CI/CD support  
### 2.1.3 Installation
From the project directory:
```bash
npm install -D vitest
```
### 2.1.4 Configuration
For frontend testing, Vitest can be configured through `vite.config.js`:
```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: \[react()],
  test: {
    environment: 'jsdom',
    setupFiles: './src/test/setup.js'
  }
});
```
The `jsdom` environment provides a browser-like environment for React component tests.
2.1.5 Test Scripts
The `package.json` can contain:
```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run"
  }
}
```
Run tests in watch mode:
```bash
npm test
```
Run tests once:
```bash
npm run test:run
```
### 2.1.6 Testing Flow
```text
Write Function
      |
      v
Create Test File
      |
      v
Run Vitest
      |
      v
Execute Test
      |
      v
Check Assertion
      |
      v
PASS / FAIL
```
# 2.2 React Testing Library
### 2.2.1 Introduction
React Testing Library (RTL) is used with Vitest to test React components.
Vitest executes the tests, while React Testing Library provides utilities for rendering components and interacting with the UI.
Jest DOM provides DOM-specific assertions, while jsdom provides a browser-like test environment.
### 2.2.2 Why We Use React Testing Library
React Testing Library focuses on how users interact with the application instead of testing internal implementation details.
The testing approach is:
```text
React Component
      |
      v
Render Component
      |
      v
Find UI Element
      |
      v
Simulate User Action
      |
      v
Check Expected Result
      |
      v
PASS / FAIL
```
### 2.2.3 Installation
Install the required packages:
```bash
npm install -D @testing-library/react @testing-library/jest-dom jsdom
```
### 2.2.4 Configuration
Create:
```text
src/test/setup.js
```
Add:
```javascript
import '@testing-library/jest-dom/vitest';
import { cleanup } from '@testing-library/react';
import { afterEach } from 'vitest';

afterEach(() => {
  cleanup();
});
```
2.2.5 Basic Usage
```javascript
import { render, screen } from '@testing-library/react';
import { test, expect } from 'vitest';
import VehicleStatus from './VehicleStatus';

test('shows vehicle status', () => {
  render(<VehicleStatus status="Available" />);

  expect(
    screen.getByText('Available')
  ).toBeInTheDocument();
});
```
2.2.6 Common Functions
Function	Purpose
`render()`	Renders a React component
`screen`	Finds elements in the rendered UI
`fireEvent`	Simulates user actions
`getByRole()`	Finds an element by role
`getByText()`	Finds an element by visible text
`getByLabelText()`	Finds form elements by label
`queryByText()`	Checks whether an element exists
### 2.2.7 Testing Flow
```text
Render Component
      |
      v
Find UI Element
      |
      v
Simulate User Action
      |
      v
Check Expected Result
      |
      v
Vitest Assertion
      |
      v
PASS / FAIL
```

## 2.3 Supertest - Backend API Testing Tool
### 2.3.1 Introduction
Supertest is a Node.js library used for testing HTTP APIs.
For TransitHub_JU, it can be used with Express.js to test backend APIs such as:
Authentication
Ride requests
Vehicles
Passenger queues
Shared rides
Notifications
Complaints
Trip history
Driver functions
Admin functions
Vitest runs the tests and Supertest sends requests to the Express application.
### 2.3.2 Why We Selected Supertest
Supertest was selected because it:    
Works well with Express.js  
Tests HTTP APIs  
Supports GET, POST, PUT, PATCH, and DELETE  
Checks HTTP status codes  
Checks response bodies  
Tests validation  
Tests error handling  
Supports authentication testing  
Works with Vitest  
Can run in CI/CD  
### 2.3.3 Installation
From the backend directory:
```bash
npm install -D supertest vitest
```
#### 2.3.4 Express Application Setup
The Express application should be exported separately from the server:
```javascript
import express from 'express';

const app = express();

app.use(express.json());

app.get('/api/vehicles', (req, res) => {
  res.status(200).json(\[
    {
      id: 1,
      name: 'Bus 1',
      status: 'Available'
    },
    {
      id: 2,
      name: 'Bus 2',
      status: 'On Route'
    }
  ]);
});

export default app;
```
### 2.3.5 Server Setup
```javascript
import app from './app.js';

app.listen(5000, () => {
  console.log('Server running on port 5000');
});
```
Keeping `app` separate allows Supertest to test the Express application without manually starting the server.
### 2.3.6 Basic Usage
```javascript
import { test, expect } from 'vitest';
import request from 'supertest';
import app from '../app.js';

test('gets vehicle list', async () => {
  const response = await request(app)
    .get('/api/vehicles');

  expect(response.status).toBe(200);
});
```
### 2.3.7 Testing POST Requests
```javascript
test('creates a ride request', async () => {
  const response = await request(app)
    .post('/api/rides')
    .send({
      pickup: 'JU Gate',
      destination: 'Science Faculty'
    });

  expect(response.status).toBe(201);
});
```
### 2.3.8 Testing Validation
```javascript
test('rejects empty ride request', async () => {
  const response = await request(app)
    .post('/api/rides')
    .send({});

  expect(response.status).toBe(400);
});
```
### 2.3.9 Testing Flow
```text
Create Test
      |
      v
Vitest
      |
      v
Supertest
      |
      v
Send HTTP Request
      |
      v
Express API
      |
      v
Receive Response
      |
      v
Check Status / Body / Headers
      |
      v
PASS / FAIL
```
## 2.4 Playwright - E2E Testing Tool 
### 2.4.1 Introduction
Playwright is an End-to-End testing framework for web applications.
It can test the application through a browser and perform actions similar to a real user, including:
Opening pages,
Filling forms,
Clicking buttons,
Navigating between pages,
Checking expected results
### 2.4.2 Why We Selected Playwright
Playwright was selected because it:  
Tests complete application workflows  
Supports modern web applications  
Tests frontend/backend communication  
Supports Chromium    
Supports Firefox  
Supports WebKit  
Supports automated repeated testing  
Provides debugging tools  
Provides test reports  
### 2.4.3 Installation
Initialize Playwright:
```bash
npm init playwright@latest
```
If Playwright is already configured:
```bash
npm install
npx playwright install
```
### 2.4.4 Basic Usage
```javascript
import { test, expect } from '@playwright/test';

test('user can login', async ({ page }) => {
  await page.goto('http://localhost:3000/login');

  await page.fill('#email', 'user@example.com');
  await page.fill('#password', 'password');

  await page.click('#loginButton');

  await expect(page).toHaveURL(/dashboard/);
});
```
### 2.4.5 Running Tests
Run all tests:
```bash
npx playwright test
```
Run a specific test:
```bash
npx playwright test tests/login.spec.js
```
Run with the browser visible:
```bash
npx playwright test --headed
```
Debug tests:
```bash
npx playwright test --debug
```
View the report:
```bash
npx playwright show-report
```
### 2.4.6 Testing Flow
```text
Playwright
     |
     v
Browser
     |
     v
React Frontend
     |
     v
Express Backend
     |
     v
Database
     |
     v
Expected Result
     |
     v
PASS / FAIL
```
## 2.5 GitHub Actions - Continous Integration tool
### 2.5.1 Introduction
GitHub Actions is the Continuous Integration and automation layer for TransitHub_JU.
It is not itself a testing framework.
The responsibilities are:
```text
Vitest          = Runs tests
RTL             = Tests React components
Supertest       = Tests backend APIs
Playwright      = Tests complete workflows
GitHub Actions  = Automates the checks
```
### 2.5.2 Why We Selected GitHub Actions
GitHub Actions was selected because the TransitHub_JU repository is hosted on GitHub.
It provides:  
GitHub integration  
Pull request integration  
Automated testing   
Automated builds  
Automated linting  
Node.js support  
Vitest support  
Supertest support  
Database service support when required  
### 2.5.3 Setup
Create the following directory:
```text
.github/
└── workflows/
    └── ci.yml
```
### 2.5.4 Basic Workflow
```yaml
name: TransitHub\_JU CI

on:
  push:
    branches: \[main, develop]

  pull\_request:
    branches: \[main, develop]

jobs:
  backend:
    runs-on: ubuntu-latest

    defaults:
      run:
        working-directory: backend

    steps:
      - uses: actions/checkout@v6

      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
          cache-dependency-path: backend/package-lock.json

      - run: npm ci
      - run: npm run lint
      - run: npm run test:run
```
### 2.5.5 Frontend CI Flow
```text
GitHub Actions
      |
      v
Checkout Code
      |
      v
npm ci
      |
      v
ESLint
      |
      v
Vite Build
      |
      v
PASS / FAIL
```
### 2.5.6 Backend CI Flow
```text
GitHub Actions
      |
      v
Checkout Code
      |
      v
npm ci
      |
      v
ESLint
      |
      v
Vitest
      |
      v
Supertest
      |
      v
PASS / FAIL
```
### 2.5.7 Pull Request Flow
```text
Feature Branch
      |
      v
Pull Request
      |
      v
GitHub Actions
      |
      v
Automated Checks
      |
      +----------------+
      |                |
     FAIL             PASS
      |                |
      v                v
 Fix Code          Code Review
                       |
                       v
                  Merge to main
```
### 2.5.8 Database Testing
Integration tests requiring a database should use a separate test database rather than production data.
Example:
```text
transit\_hub\_test
```
A temporary database service can be provided by the CI environment when required.
### 2.5.9 Secrets
Sensitive values should not be committed to the repository.
Examples include:
```text
DB\_HOST
DB\_USER
DB\_PASSWORD
JWT\_SECRET
```
These values should be stored using GitHub Secrets.

# 3. Testing Tool Comparison

## 3.1 Vitest vs Jest

| Feature | Vitest | Jest |
|---|---|---|
| Unit Testing | Yes | Yes |
| Backend Testing | Yes | Yes |
| React Testing | Yes | Yes |
| Mocking | Yes | Yes |
| Assertions | Yes | Yes |
| Code Coverage | Yes | Yes |
| Watch Mode | Yes | Yes |
| Vite Integration | Native | Requires additional configuration |
| Ecosystem | Modern | Mature |
| TransitHub_JU | Selected | Alternative |

### Why Vitest for TransitHub_JU?

Jest is a mature and widely used testing framework. Vitest provides similar capabilities while integrating naturally with Vite.

Since the TransitHub_JU frontend already uses Vite, Vitest provides a consistent environment for the project.

---

## 3.2 React Testing Library vs Enzyme

| Feature | React Testing Library | Enzyme |
|---|---|---|
| React Component Testing | Yes | Yes |
| User-focused Testing | Strong | Less focused |
| Modern React | Suitable | More limited |
| DOM Testing | Yes | Yes |
| Works with Vitest | Yes | Requires additional setup |
| TransitHub_JU | Selected | Alternative |

### Why React Testing Library?

React Testing Library focuses on testing components through user-visible behavior and interactions.

This makes it suitable for testing TransitHub_JU forms, buttons, selectors, validation messages, and other UI behavior.

---

## 3.3 Supertest vs Postman/Newman

| Feature | Supertest | Postman/Newman |
|---|---|---|
| API Testing | Yes | Yes |
| Express Integration | Excellent | External |
| Automated Tests | Yes | Yes with Newman |
| Runs Inside Test Suite | Yes | Newman runs collections |
| Vitest Integration | Yes | No direct integration |
| CI/CD | Yes | Yes |
| Manual API Exploration | Limited | Excellent |
| TransitHub_JU | Selected | Alternative |

### Why Supertest?

Supertest is integrated directly into the Node.js test environment and works naturally with Vitest.

Postman remains useful for manually exploring and debugging APIs, but Supertest is more suitable for automated backend integration tests.

---

## 3.4 Playwright vs Cypress

| Feature | Playwright | Cypress |
|---|---|---|
| E2E Testing | Yes | Yes |
| Browser Testing | Yes | Yes |
| Chromium | Yes | Yes |
| Firefox | Yes | Yes |
| WebKit | Yes | Limited |
| User Workflow Testing | Yes | Yes |
| Debugging | Yes | Yes |
| Reports | Yes | Yes |
| TransitHub_JU | Selected | Alternative |

### Why Playwright?

Playwright supports complete browser-based workflows and multiple browser engines.

It is therefore suitable for verifying important TransitHub_JU workflows from the user's perspective.

---

## 3.5 GitHub Actions vs Other CI Tools

| Feature | GitHub Actions | Jenkins | GitLab CI/CD | CircleCI |
|---|---|---|---|---|
| GitHub Integration | Excellent | Requires setup | External | External |
| Node.js Support | Yes | Yes | Yes | Yes |
| Vitest Support | Yes | Yes | Yes | Yes |
| Supertest Support | Yes | Yes | Yes | Yes |
| Pull Request Integration | Yes | Requires setup | Yes | Yes |
| Separate CI Server | No | Usually required | No | No |
| TransitHub_JU | Selected | Alternative | Alternative | Alternative |

### Why GitHub Actions?

TransitHub_JU is hosted on GitHub, so GitHub Actions provides a direct integration between the repository, pull requests, and automated testing.

## 4. Final Tool Selection

The final testing stack for TransitHub_JU is:

| Requirement | Selected Tool |
|---|---|
| Unit Testing | **Vitest** |
| React Component Testing | **React Testing Library + Vitest** |
| Backend API Integration | **Supertest + Vitest** |
| End-to-End Testing | **Playwright** |
| CI Automation | **GitHub Actions** |

Responsibilities-
```text
Vitest
  |
  +--> Unit Testing
  |
  +--> Frontend Test Runner
  |
  +--> Backend Test Runner

React Testing Library
  |
  +--> React Component Testing
  |
  +--> User Interaction Testing

Supertest
  |
  +--> Express API Testing
  |
  +--> Backend Integration Testing

Playwright
  |
  +--> End-to-End Testing
  |
  +--> Complete User Workflows

GitHub Actions
  |
  +--> Continuous Integration
  |
  +--> Automated Testing
  |
  +--> Automated Build Checks
```
---
## 5.Conclusion
TransitHub_JU uses a layered testing strategy to improve software reliability throughout development.
The selected tools are:
Vitest for unit testing and as the common test runner.
React Testing Library for React component and user interaction testing.
Supertest for backend API and integration testing.
Playwright for complete browser-based workflows.
GitHub Actions for continuous integration and automated checks.
The final testing pipeline is:
```text
Feature Development
        |
        v
Unit Testing
(Vitest)
        |
        v
Frontend Testing
(Vitest + React Testing Library)
        |
        v
Backend Integration
(Vitest + Supertest)
        |
        v
E2E Testing
(Playwright)
        |
        v
Git Push / Pull Request
        |
        v
GitHub Actions
        |
        v
Automated Checks
        |
        v
PASS / FAIL
        |
        v
Code Review
        |
        v
Merge to main
```
This approach allows TransitHub_JU to test individual functions, React components, backend APIs, and complete user workflows while automatically checking changes through GitHub Actions.
The testing strategy is designed around the project's React/Vite frontend, Node.js/Express backend, GitHub repository, and planned application features.