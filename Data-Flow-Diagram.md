# Data Flow Diagram (DFD)

## Introduction
A **Data Flow Diagram (DFD)** is a graphical representation of how data moves through a system. It helps us understand the flow of information between users, processes, and databases.

In our project **TransitHub_JU**, DFD is used to visualize how different modules interact, how data is processed, and how it is stored.  
We have designed the system using three levels of DFD:

- **Level 0 (Context Diagram)** → High-level overview of the entire system  
- **Level 1** → Decomposition of main system processes  
- **Level 2** → Detailed breakdown of each process (most detailed level)

---

##  Authors

### 🔹 Level 0
- Anika Tasnim (AT)  
- Sayma Tasnim Mitu (ST)

### 🔹 Level 1
- Nourin Mahamuda Dina (ND)  
- Anika Akter (AA)

### 🔹 Level 2
- Busrana Alme (BA)  
- Nazmus Sakib (NS)

---

##  Level 0 DFD (Context Diagram)

The **Level 0 DFD** represents the entire system as a single process and shows the interaction between external entities and the system.

- It provides a **high-level overview**
- Shows **major inputs and outputs**
- Does **not include internal details**

<img width="1013" height="561" alt="DFD Level 0" src="https://github.com/user-attachments/assets/b82f9e6d-bd2b-45a3-a866-9a25b2587189" />


---

##  Level 1 DFD

The **Level 1 DFD** breaks down the main system into multiple sub-processes such as:

- User Management  
- Ride & Fare Management  
- Queue Management  
- Vehicle Management  
- Complaint & Emergency Handling  
- Notification & Trip History  

Each process shows how data flows between:
- External entities (Passenger, Driver, Admin)  
- Internal processes  
- Data stores  

<img width="1429" height="771" alt="19307" src="https://github.com/user-attachments/assets/03f0f57e-0b86-4586-b32f-bd2d7b2c50b2" />


---
## Level 2 Data Flow Diagrams

### 1. User Management (Process 1.0)
<img width="8000" height="500" alt="User Management" src="https://github.com/user-attachments/assets/7e724d53-e10c-481c-b58f-373d695670ce" />

This Level 2 DFD decomposes **Process 1.0: User Management** into sub-processes:

- **1.1 Register User** → Captures user details and stores them in **D1: User Database**
- **1.2 Authenticate User** → Validates login credentials by accessing **D1: User Database**
- **1.3 Manage Profile** → Updates user information and writes changes to **D1**
- **1.4 Assign Roles** → Handles role-based access (Passenger/Driver/Admin)

**Data Flows:**
- User → Registration/Login Data → System  
- System ↔ **D1: User Database** → User Info Storage/Retrieval  

---


### 2. Ride and Fare Management (Process 2.0)

This Level 2 diagra
<img width="8000" height="200" alt="Ride and Fair management" src="https://github.com/user-attachments/assets/ec0892d8-0432-44e1-993b-56202978eb4c" />
m expands **Process 2.0: Ride & Fare Management**:

- **2.1 Request Ride** → Accepts ride request from user
- **2.2 Match Ride** → Communicates with **D2: Vehicle Database**
- **2.3 Calculate Fare** → Computes fare using distance/time logic
- **2.4 Process Payment** → Stores transaction in **D3: Payment Database**

**Data Stores:**
- **D2: Vehicle Database**
- **D3: Payment Database**

**Data Flows:**
- User → Ride Request → System  
- System → Fare Calculation → Payment Output  
- System ↔ **D3** → Transaction Records  

---

### 3. Queue Management (Process 3.0)
<img width="8000" height="300" alt="Queue Mangement" src="https://github.com/user-attachments/assets/97cccf37-eac9-4a98-8eba-4015bc23aa18" />

This diagram represents **Process 3.0: Queue Management**:

- **3.1 Add to Queue** → Stores requests in **D4: Queue Database**
- **3.2 Manage Queue** → Maintains order and priority
- **3.3 Assign Ride** → Sends request to Ride Management

**Data Stores:**
- **D4: Queue Database**

**Data Flows:**
- Passenger → Queue Request → System  
- System ↔ **D4** → Queue Records  
- System → Ride Assignment → Ride Module  

---
### 4. Vehicle Management (Process 4.0)
<img width="8000" height="300" alt="Vehicle Management" src="https://github.com/user-attachments/assets/656668ef-c80f-4c43-8f69-408095cf2848" />

This diagram details **Process 4.0: Vehicle Management**:

- **4.1 Add Vehicle** → Stores vehicle details in **D2: Vehicle Database**
- **4.2 Update Vehicle Info** → Modifies existing records in **D2**
- **4.3 Check Availability** → Reads vehicle status from **D2**
- **4.4 Assign Vehicle** → Links vehicle to ride requests

**Data Stores:**
- **D2: Vehicle Database**

**Data Flows:**
- Admin → Vehicle Data Input → System  
- System ↔ **D2** → Vehicle Records  

---
### 5. Complaint and Emergency Management (Process 5.0)
<img width="8000" height="300" alt="Complain and Emergency management" src="https://github.com/user-attachments/assets/48ae56d7-8f02-443e-83ac-7f3611e0edf3" />

This diagram expands **Process 5.0: Complaint & Emergency Management**:

- **5.1 Submit Complaint** → Stores complaints in **D6: Complaint Database**
- **5.2 Handle Complaint** → Processes and forwards issues
- **5.3 Trigger Emergency** → Sends alerts to admin/authority
- **5.4 Resolve Case** → Updates status in **D6**

**Data Stores:**
- **D6: Complaint Database**

**Data Flows:**
- User → Complaint/Emergency Input → System  
- System → Alert → Admin  
- System ↔ **D6** → Complaint Records  

---

### 6. Notification and Trip History (Process 6.0)
<img width="8000" height="300" alt="Notification and Trip history" src="https://github.com/user-attachments/assets/cd40f744-2656-46e4-b169-a9aafdfc75f3" />

This Level 2 DFD explains **Process 6.0: Notification & Trip History**:

- **6.1 Send Notification** → Sends alerts to users
- **6.2 Store Trip Data** → Saves trip info in **D5: Trip History Database**
- **6.3 Retrieve History** → Fetches past trip records

**Data Stores:**
- **D5: Trip History Database**

**Data Flows:**
- System → Notifications → User  
- System ↔ **D5** → Trip Records  

---

