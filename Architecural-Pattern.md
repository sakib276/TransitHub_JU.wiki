# Architecural Pattern

## Selected Architectural Pattern: Model–View–Controller (MVC)

### 4.1 Description

The **Model–View–Controller (MVC)** architectural pattern is used in the TransitHub_JU system to organize the application into three interconnected components: **Model**, **View**, and **Controller**. This separation of concerns improves code organization, maintainability, and scalability by assigning a specific responsibility to each component.

- **Model:** Manages the application's data, business logic, and database interactions.
- **View:** Represents the user interface developed using **React (Vite)** through which passengers, drivers, and administrators interact with the system.
- **Controller:** Acts as the intermediary between the View and the Model. It processes user requests, invokes the appropriate business logic, and returns the required data to the View.

Using MVC ensures that changes made to one component have minimal impact on the others, making the application easier to maintain and extend.

---

### 4.2 MVC Architecture in TransitHub_JU

<img width="940" height="627" alt="image" src="https://github.com/user-attachments/assets/176c822c-9025-4983-9e8d-996a3f818425" />

---

### 4.3 Usage / Application

The MVC architectural pattern is widely used in web-based applications because it separates user interface components from application logic and data management. In **TransitHub_JU**, the frontend is developed using **React (Vite)**, which serves as the **View**, while the backend is built with **Node.js and Express**, where **Controllers** handle API requests and interact with **Models** for business logic and database operations. Communication between the frontend and backend is performed through RESTful APIs, ensuring a clear separation of responsibilities.

### 4.4 Project Structure

```text
TransitHub_JU/
├── client/                         # View
│   ├── src/
│   │   ├── pages/
│   │   ├── components/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│
├── server/
│   ├── controllers/                # Controllers
│   │   ├── AuthController.js
│   │   ├── RideController.js
│   │   ├── QueueController.js
│   │   ├── VehicleController.js
│   │   ├── ComplaintController.js
│   │   └── NotificationController.js
│   │
│   ├── models/                     # Models
│   │   ├── User.js
│   │   ├── Ride.js
│   │   ├── Vehicle.js
│   │   ├── Queue.js
│   │   ├── Complaint.js
│   │   ├── Notification.js
│   │   └── TripHistory.js
│   │
│   ├── routes/
│   │   └── index.js
│   │
│   ├── config/
│   │   └── database.js
│   │
│   └── app.js
│
└── database/
    └── migrations/
```

| MVC Component | TransitHub_JU Implementation |
|---|---|
| **Model** | Sequelize models that manage data and interact with the MySQL database. |
| **View** | React (Vite) pages and components that provide the user interface. |
| **Controller** | Express controllers that process API requests, execute business logic, and communicate with models. |

For **TransitHub_JU**, MVC provides a structured development approach where the **React frontend (View)** remains independent of the **Express backend (Controllers and Models)**. Interface modifications do not affect business logic, while database changes can be managed independently. This modularity simplifies maintenance, testing, and future feature enhancements.

---

### 4.5 Practical Example

**Scenario: Passenger Requests a Ride**

1. The passenger opens the **Ride Request** page (**View**) and submits the pickup and destination information.
2. The request is received by the **RideController** (**Controller**).
3. The controller validates the input and invokes the **Ride Model**.
4. The **Ride Model** retrieves available vehicle information from the database and creates a new ride request.
5. The controller sends the processed information back to the View.
6. The passenger receives a ride confirmation, while the assigned driver receives a ride notification.

<img width="900" height="734" alt="image" src="https://github.com/user-attachments/assets/43f7e53c-fb0a-4146-b03a-a8e2ce484b32" />

---

### 4.6 Advantages of Using MVC in TransitHub_JU

- **Separation of Concerns:** User interface, business logic, and data management are kept independent.
- **Maintainability:** Changes to one component have minimal impact on the others.
- **Reusability:** Models and controllers can be reused across multiple views.
- **Scalability:** New features, such as online payment or GPS tracking, can be added without major changes to the existing architecture.
- **Testability:** Controllers and models can be tested independently of the user interface.
- **Parallel Development:** Frontend and backend developers can work simultaneously on different components.