# Usage

## 1. User Registration

### Flow
1. The user selects the **Register** option from the home page.
2. The system displays the registration form.
3. The user enters:
   - Name
   - University ID
   - Email
   - Phone Number
   - Password
4. The system validates all input fields.

### Condition Check
- **If** all fields are filled and the email is unique → Proceed to account creation.
- **Else** → Display a validation error message.

### System Action
- Store the new user record in the database.
- Encrypt the password before saving.

### System Response
- Display a success message.
- Trigger a success notification (if enabled).
- Redirect the user to the Login page.

### Rules
- All fields are mandatory.
- Email must be unique.
- Password must meet security requirements.

---

## 2. User Login

### Flow
1. User enters email and password.
2. System verifies credentials against the database.

### Condition Check
- **If** credentials match → Login successful.
- **Else** → Login failed.

### System Action
- Create a session/token.
- Identify the user role (Passenger, Driver, or Admin).

### System Response
- Load the appropriate dashboard.
- On failure, display an error message.

### Rules
- Only registered users can log in.
- Incorrect credentials deny access.

---

## 3. Request a Ride

### Flow
1. Passenger selects **Request Ride**.
2. Enter pickup and destination locations.
3. System searches for available vehicles.

### Condition Check
- **If** a vehicle is available → Assign the ride.
- **Else** → Place the passenger in the queue.

### System Action
- Store the ride request.
- Execute vehicle assignment logic.

### System Response
- Display ride confirmation or queue placement message.

### Rules
- Pickup and destination are required.
- A passenger can have only one active ride at a time.

---

## 4. Passenger Queue System

### Flow
1. If no vehicle is available, the passenger joins the queue.
2. System records the request time.

### Condition Check
- **If** a seat becomes available → Assign the first passenger in the queue.
- **Else** → Passenger remains in the queue.

### System Action
- Maintain queue order using FIFO.

### System Response
- Send queue position update notifications.

### Rules
- FIFO order must be strictly maintained.
- Queue updates automatically.

---

## 5. Join Shared Ride

### Flow
1. Passenger views available shared rides.
2. Passenger selects a ride.

### Condition Check
- **If** seats are available and the ride is active → Join the ride.
- **Else** → Deny the request.

### System Action
- Add passenger to the ride.
- Update available seat count.

### System Response
- Display a confirmation message.

### Rules
- Ride capacity must not be exceeded.
- Only active rides can be joined.

---

## 6. Update Vehicle Status

### Flow
1. Driver selects a vehicle.
2. Driver updates the status:
   - Available
   - Boarding
   - In Transit
   - Full
   - Maintenance

### Condition Check
- **If** the user is an authenticated driver → Allow update.
- **Else** → Reject the update.

### System Action
- Update vehicle status in the database.
- Push real-time updates to passengers.

### System Response
- Display a status update confirmation.

### Rules
- Only drivers can update vehicle status.
- Invalid status changes are rejected.

---

## 7. Submit Complaint

### Flow
1. Passenger opens the complaint form.
2. Enter complaint category and description.

### Condition Check
- **If** description is not empty → Submit complaint.
- **Else** → Display an error message.

### System Action
- Store the complaint.
- Notify the administrator.

### System Response
- Display complaint submission confirmation.

### Rules
- Complaint description cannot be empty.
- Complaint must be linked to the user's account.

---

## 8. Report Emergency

### Flow
1. User presses the **Emergency** button.
2. Select an emergency type.

### Condition Check
- Emergency requests are always treated as **high priority**, unless the data is invalid.

### System Action
- Send an emergency alert to the administrator.
- Attach trip and vehicle information automatically.
- Flag the vehicle.

### System Response
- Immediately display emergency confirmation.

### Rules
- Highest priority operation.
- Emergency report must include trip context.

---

## 9. View Trip History

### Flow
1. User opens the **Trip History** page.
2. System retrieves previous trips.

### Condition Check
- **If** the user is authenticated → Display trip history.
- **Else** → Deny access.

### System Action
- Retrieve trips in chronological order.

### System Response
- Display the trip history successfully.

### Rules
- Users can view only their own trip history.

---

## 10. Manage Vehicles & Drivers (Admin)

### Flow
1. Admin opens the dashboard.
2. Add, update, or remove vehicles and drivers.

### Condition Check
- **If** the user is an administrator → Allow changes.
- **Else** → Deny access.

### System Action
- Update the database.
- Refresh system-wide data.

### System Response
- Display a success message.

### Rules
- Only administrators have access.
- Duplicate entries are not allowed.