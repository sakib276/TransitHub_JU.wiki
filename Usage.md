# 5. Usage

---

## 5.1 User Registration

### Flow:
- The user selects the Register option from the home page.  
- The system displays the registration form.  
- The user enters name, university ID, email, phone number, and password.  
- The system validates all input fields.  

### Condition Check:
- IF all fields are filled AND email is unique → proceed to account creation.  
- ELSE → show validation error message.  

### System Action:
- New user record is stored in the database.  
- Password is securely encrypted before saving.  

### System Response:
- Success message is displayed.  
- A success sound/notification is triggered (if enabled).  
- User is redirected to the login page.  

### Rules:
- All fields are mandatory.  
- Email must be unique.  
- Password must meet security requirements.  

---

## 5.2 User Login

### Flow:
- User enters email and password.  
- System verifies credentials against database.  

### Condition Check:
- IF credentials match → login successful.  
- ELSE → login failed.  

### System Action:
- On success, session/token is created.  
- User role is identified (Passenger / Driver / Admin).  

### System Response:
- Appropriate dashboard is loaded.  
- On failure, error message is displayed.  

### Rules:
- Only registered users can log in.  
- Incorrect credentials deny access.  

---

## 5.3 Request a Ride

### Flow:
- Passenger selects “Request Ride”.  
- Pickup and destination are entered.  
- System searches available vehicles.  

### Condition Check:
- IF vehicle available → ride is assigned.  
- ELSE → user is placed in queue.  

### System Action:
- Ride request is stored.  
- Vehicle assignment logic is executed.  

### System Response:
- Ride confirmation OR queue placement message is shown.  

### Rules:
- Pickup and destination are required.  
- One active ride per passenger only.  

---

## 5.4 Passenger Queue System

### Flow:
- If no vehicle is available, user joins queue.  
- System records request time.  

### Condition Check:
- IF seat becomes available → first user in queue is assigned.  
- ELSE → user remains in queue.  

### System Action:
- Queue order maintained using FIFO.  

### System Response:
- Queue position update notification is sent.  

### Rules:
- FIFO must be strictly followed.  
- Queue updates automatically.  

---

## 5.5 Join Shared Ride

### Flow:
- Passenger views available shared rides.  
- Passenger selects a ride.  

### Condition Check:
- IF seats available AND ride active → join allowed.  
- ELSE → request denied.  

### System Action:
- Passenger is added to ride.  
- Seat count is updated.  

### System Response:
- Confirmation message is displayed.  

### Rules:
- Capacity must not be exceeded.  
- Only active rides are joinable.  

---

## 5.6 Update Vehicle Status

### Flow:
- Driver selects vehicle.  
- Status is updated (Available, Boarding, In Transit, Full, Maintenance).  

### Condition Check:
- IF user is authenticated driver → update allowed.  
- ELSE → update rejected.  

### System Action:
- Vehicle status updated in database.  
- Real-time update is pushed to passengers.  

### System Response:
- Status update confirmation is shown.  

### Rules:
- Only drivers can update status.  
- Invalid status changes are rejected.  

---

## 5.7 Submit Complaint

### Flow:
- Passenger opens complaint form.  
- Category and description are entered.  

### Condition Check:
- IF description is not empty → submit allowed.  
- ELSE → error shown.  

### System Action:
- Complaint stored in system.  
- Admin is notified.  

### System Response:
- Complaint submission confirmation is shown.  

### Rules:
- Complaint must not be empty.  
- Linked to user account.  

---

## 5.8 Report Emergency

### Flow:
- User presses Emergency button.  
- Emergency type selected.  

### Condition Check:
- Always high priority (no rejection unless invalid data).  

### System Action:
- Emergency alert sent to admin.  
- Trip and vehicle data attached automatically.  
- Vehicle is flagged.  

### System Response:
- Emergency confirmation alert is shown immediately.  

### Rules:
- Highest priority operation.  
- Must include trip context.  

---

## 5.9 View Trip History

### Flow:
- User opens Trip History page.  
- System fetches past rides.  

### Condition Check:
- IF user is authenticated → data shown.  
- ELSE → access denied.  

### System Action:
- Trips retrieved in chronological order.  

### System Response:
- Trip list displayed successfully.  

### Rules:
- Users can only view their own history.  

---

## 5.10 Manage Vehicles & Drivers (Admin)

### Flow:
- Admin accesses dashboard.  
- Adds/updates/removes vehicles or drivers.  

### Condition Check:
- IF user is admin → changes allowed.  
- ELSE → access denied.  

### System Action:
- Database is updated.  
- System-wide data is refreshed.  

### System Response:
- Action success message is displayed.  

### Rules:
- Only admins have access.  
- Duplicate entries are not allowed.  