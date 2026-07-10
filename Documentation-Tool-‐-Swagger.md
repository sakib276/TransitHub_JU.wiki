# Exploration Report: API Documentation Tool (Swagger / OpenAPI)

**Prepared by**
**Anika Tasnim (AT)**
**Busrana Alme (BA)**
**Nourin Mahmuda Dina (ND)**

**July 2026**

# 1. Introduction

As part of our project work, **we explored** **Swagger (OpenAPI)** to understand how to document backend APIs properly. API documentation is important because it helps us understand how the frontend and backend communicate with each other.

In our project **TransitHubJU**, we are using **Express.js** for the backend. So, Swagger can help us clearly describe all API routes, what data they take, and what they return. In this report, we explain what we learned during **our exploration**.

# 2. Overview of Swagger (OpenAPI)

Swagger (also called OpenAPI) is a tool used to document APIs. It helps developers see all API details in one place.

Instead of reading backend code, we can just open Swagger UI and understand:

* what APIs are available
* what inputs they need
* what outputs they give

Swagger also allows us to test APIs directly from the browser, which makes things easier.

## 2.1 Swagger Structure

Swagger documentation is usually written in **YAML** or **JSON** format.

It includes:

* basic API info (name, version)
* list of endpoints (routes)
* request details (input data)
* response details (output data)

This helps anyone understand the API without opening the source code.

## 2.2 Example of Swagger Documentation

Below is a simple example:

```yaml
openapi: 3.0.0
info:
  title: TransitHubJU API
  version: 1.0.0

paths:
  /users:
    get:
      summary: Get all users
      description: Returns a list of users
      responses:
        200:
          description: Successful response
```

# 3. Common Swagger Components

Some important parts of Swagger:

* **paths** → API routes
* **get, post, put, delete** → types of requests
* **parameters** → input values
* **requestBody** → data sent to server
* **responses** → output from server
* **schemas** → structure of data

# 4. Swagger UI (Main Feature)

Swagger gives a very useful interface called **Swagger UI**.

In this UI, we can:

* see all APIs
* click and open each API
* give input values
* click “Try it out”
* see the response instantly

So, we don’t always need tools like Postman.

# 5. How to Use Swagger

We can easily add Swagger to our Express project.

## 5.1 Steps

1. Install packages:

```bash
npm install swagger-ui-express swagger-jsdoc
```

2. Add configuration:

```javascript
const swaggerUi = require('swagger-ui-express');
const swaggerJsdoc = require('swagger-jsdoc');

const options = {
  definition: {
    openapi: '3.0.0',
    info: {
      title: 'TransitHubJU API',
      version: '1.0.0',
    },
  },
  apis: ['./routes/*.js'],
};

const specs = swaggerJsdoc(options);
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(specs));
```

3. Open in browser:

```
http://localhost:3000/api-docs
```

Then you will see the Swagger UI.

# 6. Best Practices

From **our exploration**, we found:

* write simple and clear descriptions
* explain all inputs (parameters)
* explain what the API returns
* keep documentation updated
* use examples when needed

# 7. Why Use Swagger for TransitHubJU?

For our project, Swagger is helpful because:

### Easy to Understand

We can understand APIs without reading code.

### Easy Testing

We can test APIs directly in browser.

### Team Work

Frontend and backend team can work easily using the documentation.

### Clean Structure

Everything stays organized in one place.

# 8. Conclusion

Swagger is a very useful tool for API documentation. It makes APIs easy to understand and test.

For **TransitHubJU**, it will help us clearly document all backend routes and make our project easier to manage in the future.

Using Swagger, we don’t always need to open the source code to understand how APIs work, which saves time and effort.
