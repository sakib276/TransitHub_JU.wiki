<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architectural Pattern</h1><h2>Selected Architectural Pattern: Model–View–Controller (MVC)</h2><h3>4.1 Description</h3><p>The <strong>Model–View–Controller (MVC)</strong> architectural pattern is used in the TransitHub_JU system to organize the application into three main components: <strong>Model, View, and Controller</strong>. This separation of concerns improves code organization, maintainability, and scalability by assigning specific responsibilities to different parts of the application.</p><ul><li><p><strong>Model:</strong> Manages application data, business logic, and database interactions.</p></li><li><p><strong>View:</strong> Represents the user interface developed using <strong>React (Vite)</strong> through which passengers, drivers, and administrators interact with the system.</p></li><li><p><strong>Controller:</strong> Acts as the intermediary between the View and the Model. It processes user requests, applies the required business logic, and communicates with the Model.</p></li></ul><p>In TransitHub_JU, the MVC structure is organized in a <strong>feature-based manner</strong>, where each major system functionality contains its related routes, controllers, and models in a separate feature module. This keeps the MVC components organized according to system functionality while maintaining the separation between the user interface, application logic, and data management.</p><hr><h3>4.2 MVC Architecture in TransitHub_JU</h3><hr><h3>4.3 Usage / Application</h3><p>The MVC architectural pattern is widely used in web-based applications because it separates user interface components from application logic and data management. In <strong>TransitHub_JU</strong>, the frontend is developed using <strong>React (Vite)</strong>, which serves as the <strong>View</strong> layer, while the backend is built with <strong>Node.js and Express</strong>, where <strong>Controllers</strong> handle API requests and interact with <strong>Models</strong> for business logic and database operations.</p><p>The MVC components are organized according to individual system features such as authentication, fare management, ride requests, driver and vehicle management, vehicle status, and notifications. Communication between the React frontend and Express backend is performed through RESTful APIs.</p><hr><h3>4.4 Project Structure</h3><pre><code class="language-text">TransitHub_JU/
│
├── frontend/                       # View - React (Vite)
│   ├── public/
│   │
│   └── src/
│       ├── app/
│       │   ├── App.jsx
│       │   ├── routes.jsx
│       │   └── main.jsx
│       │
│       ├── shared/
│       │   ├── Navbar.jsx
│       │   ├── Footer.jsx
│       │   ├── Button.jsx
│       │   ├── Loading.jsx
│       │   └── api.js
│       │
│       └── features/
│           │
│           ├── auth/
│           │   ├── pages/
│           │   │   ├── Login.jsx
│           │   │   └── Register.jsx
│           │   ├── components/
│           │   │   └── AuthForm.jsx
│           │   └── authApi.js
│           │
│           ├── fare/
│           │   ├── pages/
│           │   │   └── Fare.jsx
│           │   ├── components/
│           │   │   └── FareCard.jsx
│           │   └── fareApi.js
│           │
│           ├── ride-request/
│           │   ├── pages/
│           │   │   └── RideRequest.jsx
│           │   ├── components/
│           │   │   └── RideForm.jsx
│           │   └── rideApi.js
│           │
│           ├── driver-vehicle/
│           │   ├── pages/
│           │   │   ├── ManageDrivers.jsx
│           │   │   └── ManageVehicles.jsx
│           │   ├── components/
│           │   │   ├── DriverTable.jsx
│           │   │   └── VehicleTable.jsx
│           │   └── driverVehicleApi.js
│           │
│           ├── vehicle-status/
│           │   ├── pages/
│           │   │   └── VehicleStatus.jsx
│           │   ├── components/
│           │   │   └── StatusSelector.jsx
│           │   └── vehicleStatusApi.js
│           │
│           └── notification/
│               ├── pages/
│               │   └── Notifications.jsx
│               ├── components/
│               │   └── NotificationCard.jsx
│               └── notificationApi.js
│
├── backend/                        # Controller + Model
│   └── src/
│       ├── app.js
│       ├── server.js
│       │
│       ├── config/
│       │   └── database.js
│       │
│       ├── shared/
│       │   └── middleware/
│       │       └── authMiddleware.js
│       │
│       └── features/
│           │
│           ├── auth/
│           │   ├── authRoutes.js
│           │   ├── authController.js
│           │   └── authModel.js
│           │
│           ├── fare/
│           │   ├── fareRoutes.js
│           │   ├── fareController.js
│           │   └── fareModel.js
│           │
│           ├── ride-request/
│           │   ├── rideRoutes.js
│           │   ├── rideController.js
│           │   └── rideModel.js
│           │
│           ├── driver-vehicle/
│           │   ├── driverVehicleRoutes.js
│           │   ├── driverVehicleController.js
│           │   └── driverVehicleModel.js
│           │
│           ├── vehicle-status/
│           │   ├── vehicleStatusRoutes.js
│           │   ├── vehicleStatusController.js
│           │   └── vehicleStatusModel.js
│           │
│           └── notification/
│               ├── notificationRoutes.js
│               ├── notificationController.js
│               └── notificationModel.js
│
├── database/
│   ├── schema.sql
│   └── seed.sql
│
├── tests/
│   ├── api/
│   └── e2e/
│
├── .gitignore
├── README.md
└── package.json
</code></pre>
MVC Component | TransitHub_JU Implementation
-- | --
Model | Feature-specific models such as authModel.js, fareModel.js, rideModel.js, etc., which manage data and interact with the MySQL database.
View | React (Vite) pages and components such as Login.jsx, Fare.jsx, RideRequest.jsx, and other UI components.
Controller | Express controllers such as authController.js, fareController.js, and rideController.js, which process API requests and communicate with models.

<p>The project structure combines <strong>MVC with feature-based organization</strong>. Instead of placing all Models, Controllers, and Views into separate global folders, related files are grouped according to their functionality. For example, the authentication feature contains its own routes, controller, model, pages, components, and API communication logic.</p><p>This organization keeps the MVC responsibilities clear while making the application easier to maintain and extend. The React frontend remains responsible for the View, while the Express backend handles Controllers and Models.</p><hr><h3>4.5 Practical Example</h3><p><strong>Scenario: Passenger Requests a Ride</strong></p><ol><li><p>The passenger opens the <strong>Ride Request</strong> page (<code inline="">RideRequest.jsx</code>) in the React frontend (<strong>View</strong>).</p></li><li><p>The passenger enters the pickup and destination information using <code inline="">RideForm.jsx</code>.</p></li><li><p>The <code inline="">rideApi.js</code> module sends the request to the backend through a RESTful API.</p></li><li><p>The request is received by <code inline="">rideRoutes.js</code>.</p></li><li><p>The <code inline="">rideController.js</code> (<strong>Controller</strong>) validates the request and processes the required business logic.</p></li><li><p>The controller communicates with <code inline="">rideModel.js</code> (<strong>Model</strong>) to retrieve or store the required ride information in the database.</p></li><li><p>The processed result is returned through the API.</p></li><li><p><code inline="">RideRequest.jsx</code> displays the result to the passenger.</p></li></ol><hr><h3>4.6 Advantages of Using MVC in TransitHub_JU</h3><ul><li><p><strong>Separation of Concerns:</strong> User interface, business logic, and data management are separated.</p></li><li><p><strong>Maintainability:</strong> Changes to one part of the system have minimal impact on other parts.</p></li><li><p><strong>Feature Organization:</strong> Related MVC components are grouped together according to system functionality.</p></li><li><p><strong>Reusability:</strong> Shared React components, models, and backend logic can be reused where appropriate.</p></li><li><p><strong>Scalability:</strong> New features can be added as independent modules without significantly changing existing features.</p></li><li><p><strong>Testability:</strong> Controllers, models, APIs, and frontend components can be tested independently.</p></li><li><p><strong>Parallel Development:</strong> Frontend and backend developers can work simultaneously on different features.</p></li><li><p><strong>Clear Responsibility:</strong> React handles the View, Express Controllers handle requests and logic, and Models handle data and database operations.</p></li></ul><p>For <strong>TransitHub_JU</strong>, MVC combined with feature-based organization provides a structured development approach where the <strong>React frontend serves as the View</strong>, while the <strong>Express backend implements the Controller and Model components</strong>. Grouping these components by feature makes the system modular while preserving the fundamental principles of MVC.</p></body></html><!--EndFragment-->
</body>
</html>