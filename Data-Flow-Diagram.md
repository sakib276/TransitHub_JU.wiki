The **Data Flow Diagram (DFD)** illustrates how data moves through the **TransitHub_JU** system. It shows the interaction between external users, system processes, and databases. The diagrams are organized into multiple levels, where each level provides a more detailed view of the system.



## Authors
## Prepared By

- **Nourin Mahmoda Dina (ND)**
- **Nazmus Sakib (NS)**
- **Sayma Tasnim (ST)**

---
# DFD Level 0 (Context Diagram)

## Description

The **Level 0 DFD** presents a high-level overview of the entire **TransitHub_JU** system as a single process. It illustrates how external entities communicate with the system without revealing any internal processing.

## Data Flow Diagram Using Software Tool (draw io)
<img width="800" height="665" alt="DFD drawio" src="https://github.com/user-attachments/assets/3f7f266d-38f0-4bc3-96a6-0fc971b82f09" />

## Hand-drawn Data Flow Diagram
<img width="1000" height="779" alt="handwritten dfd" src="https://github.com/user-attachments/assets/432a945b-8d4c-448e-acdc-22e510bbac5f" />


### External Entities

- Student / Staff (Passenger)
- Driver
- Administrator

### Main Data Flows

- User registration and login
- Ride request and cancellation
- Queue position updates
- Ride assignment
- Notifications
- Reports and analytics

### Purpose

- Shows the overall boundary of the system.
- Identifies all external users interacting with TransitHub_JU.
- Provides a simple overview of system inputs and outputs.

---

# DFD Level 1

## Description

The **Level 1 DFD** decomposes the **TransitHub_JU** system into its major functional modules. Each module interacts with the appropriate database and exchanges information with users.
<img width="707" height="693" alt="DFD L2 drawio" src="https://github.com/user-attachments/assets/cf8acf00-66f5-4eca-b1b6-d7c351d724d2" />



## Main Processes

### 1.0 User Management

**Handles:**

- User registration
- Login
- Authentication
- Profile management

**Database:**

- **D1 – User Database**

---

### 2.0 Ride Management

**Handles:**

- Ride requests
- Ride cancellation
- Ride information

**Database:**

- **D2 – Ride Database**

---

### 3.0 Queue Management

**Handles:**

- Queue generation
- Queue updates
- Ride assignment based on queue

**Database:**

- **D3 – Queue Database**

---

### 4.0 Driver Management

**Handles:**

- Driver login
- Ride acceptance/rejection
- Ride status updates
- Online/Offline status

**Database:**

- **D4 – Driver Database**

---

### 5.0 Notification Management

**Handles:**

- Creating notifications
- Sending notifications
- Delivery status

**Database:**

- **D5 – Notification Database**

---

### 6.0 Reporting & Analytics

**Handles:**

- System reports
- Analytics
- Statistics

**Database:**

- **D6 – Report Database**

---

## Purpose

- Breaks the system into major modules.
- Shows interactions between processes, users, and databases.
- Provides a functional overview of the entire application.

---

# DFD Level 2

## Description

The **Level 2 DFD** further decomposes each Level 1 process into smaller sub-processes, illustrating the internal workflow of every major module.

## 1.0 User Management

### Sub-processes

- **1.1 User Registration**
- **1.2 User Authentication**
- **1.3 Manage Profile**

These processes validate user information, authenticate login credentials, and update profile details before storing data in the **User Database**.

---

## 2.0 Ride Management

### Sub-processes

- **2.1 Create / Cancel Ride Request**
- **2.2 Manage Ride Details**

These processes receive ride requests, maintain ride information, and update the **Ride Database**.

---

## 3.0 Queue Management

### Sub-processes

- **3.1 Get Queue Position**
- **3.2 Assign Ride from Queue**
- **3.3 Update Queue Status**

These processes calculate queue positions, assign rides based on priority, and maintain queue records.

---

## 4.0 Driver Management

### Sub-processes

- **4.1 Driver Authentication**
- **4.2 Manage Assigned Ride**
- **4.3 Update Ride Status**

These processes authenticate drivers, manage assigned rides, and update ride progress.

---

## 5.0 Notification Management

### Sub-processes

- **5.1 Create Notification**
- **5.2 Send Notification**

These processes generate notifications and deliver them to students and drivers.

---

## 6.0 Reporting & Analytics

### Sub-processes

- **6.1 Generate Reports**

This process retrieves system data to generate reports, analytics, and statistics for administrators.

---

## Purpose

- Explains the internal workflow of each major module.
- Shows how every module performs its tasks through smaller sub-processes.
- Provides sufficient detail for system analysis and implementation.
