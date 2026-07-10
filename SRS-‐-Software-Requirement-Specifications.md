# Software Requirements Specification

# TransitHub_JU - Campus Transportation Management System, Jahangirnagar University

# 1. Introduction

Getting around a university campus is something everyone needs to do every day — to class, to exams, to everywhere in between. When it's coordinated by hand, it gets messy: delays, mixed-up communication between passengers and drivers, and no reliable way to find a ride when you need one.

TransitHub_JU is a web-based system built to fix that, specifically for Jahangirnagar University's campus. It brings ride requests, vehicle availability, fares, and driver coordination into one place, so getting around campus feels organized instead of chaotic.

## 1.1 Purpose

TransitHub_JU exists to make campus transportation faster, more reliable, and easier to use.

Through it, people can:

- Request a ride
- Check which vehicles are available
- See fare information upfront
- Join shared rides with others heading the same way
- Get real-time updates as a passenger or driver

On the administrative side, the system gives transport staff the tools to manage vehicles and drivers, keep fares consistent, and handle complaints or emergencies without anything slipping through the cracks. In short: fewer delays, less confusion, and a fairer transportation experience for everyone on campus.

## 1.2 Intended Audience and Use

This document is the primary reference for building, testing, deploying, and maintaining TransitHub_JU. It defines what the system needs to do (functional requirements) and how well it needs to do it (non-functional requirements), so everyone involved shares the same understanding of the project.

| Audience | How they use this document |
|----------|----------------------------|
| Development Team | To understand what needs to be built, and how it should behave. |
| Testing Team | To write test cases and verify that what's built actually works as specified. |
| Project Manager / Team Lead | To track progress, manage scope, and keep the project on schedule. |
| University Transport Administration | To judge whether the system actually solves their transportation problems. |
| Future Maintenance Team | To use as a reference when fixing or extending the system later. |

Everyone involved should treat this document as the authoritative reference for the system's scope and expected behavior, from development through deployment and maintenance.

## 1.3 Product Scope

TransitHub_JU is a web-based transport system for Jahangirnagar University that connects students, staff, and drivers in a fair, organized way — no more guessing who's available or what the "real" fare is.

### Objectives

- Build a fair, organized transportation system on campus.
- Cut down passenger waiting time.
- Keep fares transparent and fixed.
- Improve communication between passengers and drivers.
- Make managing vehicles and drivers easier.

### Goals

- Cut out unfair practices like overcharging or route favoritism.
- Get more use out of the vehicles already on campus.
- Make things safer through emergency reporting and complaint tracking.
- Give students and staff a transportation experience they can actually rely on.

### Benefits

- Fair ride allocation through queueing.
- Easy access to vehicle information.
- No more guessing on fares — everything's transparent.
- Faster response when something goes wrong.
- Better driver accountability.
- Real data to help admins make better decisions.

### Business Value

- Improves the university's transportation services overall.
- Boosts student satisfaction.
- Makes better use of existing transportation resources.
- Gives administrators real insight into what's happening on the ground.

## 1.4 Risk definition

- System Misuse — Some students or drivers might send fake requests or try to game the system.
- Driver Non-Compliance — Not every driver may follow the rules or respond to app-based requests.
- Internet Dependency — Weak network coverage in parts of campus could disrupt the service.
- Manual Data Accuracy — Since there's no GPS, vehicle status depends on drivers updating it themselves. If they forget or delay, ride matching gets thrown off.
- Emergency Feature Misuse — Some passengers might misuse the emergency button just to jump the queue.
- Data Privacy — Personal info like contact details and trip history needs to stay protected.
- System Overload — A lot of people using the app at once, especially during peak hours, could slow things down.

# 2. Overall Description

TransitHub_JU is the one place where ride coordination, vehicle info, fares, notifications, and admin oversight all come together — built specifically around how passengers, drivers, and administrators each use the system differently.

## 2.1 User Classes and Characteristics

### Passenger (Student / Staff)

- Primary users of the system; includes students, faculty, and staff.
- Comfortable with smartphones and web apps.
- Needs a simple, user-friendly interface for booking rides.
- Wants to see route info and fares before requesting a ride.
- Relies on real-time notifications for confirmations, queue status, and trip updates.
- May join shared rides with others on the same route.
- Can submit complaints, feedback, or emergency reports during or after a trip.
- Has access to their own trip history.

### Driver (Rickshaw / Cart Driver)

- Provides transportation on assigned campus routes.
- May have limited technical experience and use basic or low-end smartphones.
- Needs a simple, minimal-navigation interface.
- Updates availability status and current stand/location through the system.
- Starts and ends trips with minimal interaction.
- Receives ride assignments and trip-related notifications.
- Needs large, easy-to-use controls for quick access to essential functions.

### System Administrator

- Manages and monitors the overall transportation system.
- Technically comfortable with web-based management tools.
- Manages vehicles, drivers, routes, and system configuration.
- Assigns drivers/vehicles to routes and updates vehicle status (Active, Under Maintenance, Inactive).
- Monitors ride operations and system activity.
- Handles complaints, feedback, and emergency reports.
- Needs access to administrative tools, reports, and system-wide data.

## 2.2 User Needs

### Passengers — mostly comfortable with basic smartphone use, use the app often, and want things simple.

- Easy sign-up and login
- A clear list of available vehicles and routes
- A fast way to book a ride
- Upfront fare information
- Ride status notifications
- Trip history
- A way to submit feedback or complaints

### Drivers — often on low-end devices, need quick, no-fuss interactions.

- A clear view of incoming ride requests
- An easy way to toggle availability
- A fast way to start/end trips
- Basic route and passenger information

### Administrators — tech-comfortable, working from desktops, with more control but less frequent use.

- Ability to manage users
- Manage vehicles and routes
- Monitor ride activity
- Handle complaints and emergencies
- Pull basic reports

## 2.3 Operating Environment

- **Platform:** Web-based, accessed through a browser — no native mobile app in this version.
- **Devices:** Smartphones for passengers, basic/low-end phones for drivers, desktops or laptops for admins.
- **Supported browsers:** Google Chrome, Mozilla Firefox.
- **Internet:** Requires a basic connection; should still function (just slower) on weaker networks.

## 2.4 Constraints

### Technical

- Web-based only — no native mobile app in this phase.
- Requires an internet connection; there's no offline mode.
- Driver-facing screens must work well on low-end devices.
- No GPS or real-time location tracking for normal use — vehicle status is updated manually by drivers and admins based on fixed routes. The one exception: during a reported emergency, the system may use the reporting device's location if it's available.

### Operational

- Limited to Jahangirnagar University's campus — no off-campus rides.
- Routes and fares are fixed by the transport authority; passengers can't request custom ones.
- Only registered users (students, drivers, admins) can access the system — no guest access.

### Performance

- During peak times (after classes, exam season), the system might slow down, since there's no load balancing or auto-scaling built in yet.

### Time

- The whole project — planning through delivery — must be finished within one semester, so some nice-to-have features may need to wait for a future version. (This is part of why priority levels have been added to each feature below.)

## 2.5 Assumptions and Dependencies

- Passengers have access to a smartphone or browser.
- Only administrators can set or change fare rates — not negotiable by anyone else.
- Users know the basics of using a web app.
- Campus internet is good enough for normal system use.
- Each driver is tied to one vehicle at a time; no multi-vehicle setups in this version.
- Since there's no GPS, drivers and admins are expected to manually update vehicle status themselves.
- The number of concurrent users will stay within what a single server can handle.
- The system depends on an SMS or email gateway (for OTP delivery) being available and reasonably fast — see Section 3.4.

# 3. External Interface Requirements

## 3.1 User Interfaces

- A responsive web interface that adapts to desktop, tablet, and phone screens without needing a separate mobile app.
- Passenger and admin interfaces can be information-dense; the driver interface must stay minimal, with large touch targets suited to basic phones.
- Every error state must show a plain-language message and, where applicable, a retry option (this rule appears throughout Section 4 below).

## 3.2 Hardware Interfaces

- No dedicated hardware is required. The system runs entirely on standard smartphones, tablets, and desktop/laptop browsers.
- No GPS, RFID, or other location hardware is used, except for opportunistically reading device location during an emergency report, if the device provides it.

## 3.3 Software Interfaces

- Browsers: Google Chrome and Mozilla Firefox (current versions).
- OTP/Notification delivery: An SMS gateway and/or email service for sending OTPs, ride notifications, and alerts. (Provider to be chosen by the development team — not yet specified.)
- Database: A backend data store for users, vehicles, rides, fares, complaints, and notification logs (technology to be chosen by the development team).

## 3.4 Communications Interfaces

- All client-server communication must use HTTPS (SSL/TLS) — see Section 5.3, Security.
- OTP delivery relies on a third-party SMS or email gateway; if that gateway is slow or unavailable, OTP-based login (used by drivers, see FR-1.2) will be affected. This dependency should be noted as a risk if a provider hasn't been chosen yet.

# 4. Functional Requirements

Each feature below lists user stories by role, followed by numbered acceptance criteria (what "done" looks like, including edge cases). A Priority tag (Must / Should / Could) is suggested for each feature — please confirm with your team before locking scope for the semester.

---

# FR-1: User Login & Registration — Priority: Must

## FR-1.1 — Student / Staff Registration & Login

As a student or staff member, I want to register with my email or phone number and log in with a secure password, so I can safely access transportation services. I also want to reset my password if I forget it.

1. **Registration** — User enters a valid email/phone and password. System checks all fields are filled, formatted correctly, and the password is strong enough. A verification OTP or link is sent; once confirmed, the account is created and stored securely with a success message.
2. **Successful Login** — Matching credentials let the user in.
3. **Failed Login** — Wrong credentials show an error, and the system tracks the number of failed attempts.
4. **Account Lock** — After 5 consecutive failed attempts, the account locks for 10 minutes, with a message explaining why.
5. **Password Reset** — User requests a reset, receives an OTP/link on their registered contact, and can set a new password once verified.
6. **Input Validation** — Empty fields, wrong formats, or weak passwords are rejected with a specific message for each case.

## FR-1.2 — Driver Login (OTP-based)

As a driver, I want to register and log in with my phone number and an OTP, so I can get into my dashboard quickly without remembering a password.

1. **Successful OTP Login** — Correct OTP entry logs the driver in.
2. **Wrong OTP** — Incorrect code shows an error and counts toward the failed-attempt limit.
3. **Expired OTP** — Old OTPs are rejected; the driver must request a new one.
4. **Resend OTP** — A new OTP can be requested after a short cooldown.
5. **Too Many Failed Attempts** — Repeated wrong OTPs temporarily block login to prevent abuse.

## FR-1.3 — Secure Authentication (System-level)

As an administrator, I want authentication handled securely so only the right people can get in.

1. Passwords are always stored hashed or encrypted, never in plain text.
2. Login attempts are tracked and lockout rules are enforced automatically.
3. OTPs are generated, sent, and verified securely.
4. The login process stays reliable and resistant to tampering.

---

# FR-2: View Available Vehicles

## FR-2.1 — Passenger view

As a passenger, I want to see which vehicles are around and how many seats are open, so I can decide whether to request a ride, wait, or walk.

1. **Viewing Vehicles** — Each vehicle's stand/route and available seats are shown, refreshed regularly.
2. **No Vehicles Available** — A "No vehicles available" message shows when nothing's active.
3. **Auto-Refresh** — The list updates itself automatically.
4. **Data Load Failure** — A clear error shows if the info can't load.

## FR-2.2 — Driver view

As a driver, I want my current stand and seat count visible to passengers, so they can find me easily.

1. **Status Update** — Driver updates stand/route; passengers see it immediately.
2. **Seat Update** — Seats update (manually or automatically after an accepted request) and reflect instantly.
3. **Loss of Internet** — If the driver goes offline, their last known status stays visible, marked "may be outdated."
4. **Bad Data** — Invalid seat counts or broken updates are rejected and logged.
5. **Inactive Driver** — No updates for a while marks the driver inactive and hides them from passengers.

## FR-2.3 — System-level tracking

1. **Continuous Tracking** — Status updates are stored immediately as they arrive.
2. **Staying in Sync** — Everyone sees the same updated data at the same time.
3. **Data Validation** — Bad or malformed updates are caught and rejected before saving.
4. **Handling Heavy Traffic** — Bursts of updates are processed smoothly via a queue.
5. **Failure Recovery** — Failed updates retry automatically and get logged.
6. **Keeping Data Fresh** — Stale entries are checked and cleaned up periodically.

---

# FR-3: Request a Ride

## FR-3.1 — Passenger: Requesting

As a passenger, I want to request a ride by picking my pickup point, destination, and seat count, so I know drivers have gotten my request.

1. **Submit Request** — Valid details are sent to available drivers.
2. **Driver Accepts** — Passenger is notified with driver details and status.
3. **No Driver Available** — Passenger is told and offered the queue instead.
4. **Invalid Info** — Missing/wrong fields are rejected with a clear message.
5. **Unsupported Area** — Requests outside the service area are blocked.
6. **Not Enough Seats** — If no vehicle fits the request, the passenger is asked to lower the count or wait.
7. **Duplicate Request** — Only one active request is allowed at a time per passenger.
8. **Submission Failure** — A network issue prompts the passenger to retry later.

## FR-3.2 — Passenger: Cancelling

As a passenger, I want to cancel a pending or accepted ride before it starts, so I can change plans and let the driver know.

1. **Cancel Successfully** — Cancelling notifies the assigned driver immediately.
2. **No Active Ride** — A simple message shows if there's nothing to cancel.
3. **Too Late to Cancel** — Cancellation is blocked once a ride has started or finished.
4. **Already Cancelled** — A second cancel attempt just shows the current status.
5. **Status Changed Mid-Process** — The system catches status changes mid-cancellation and prevents mistakes.
6. **Processing Failure** — A failed cancellation shows an error message.

## FR-3.3 — Driver

As a driver, I want to view and respond to ride requests based on my availability and seats, so I can manage trips efficiently.

1. **Accept Request** — Accepting assigns and notifies the passenger.
2. **Reject Request** — Rejecting passes the request to other drivers.
3. **Already Taken** — If another driver accepts first, the request disappears from the list.
4. **Not Enough Seats** — Accepting beyond capacity is blocked.
5. **Driver Unavailable** — Offline drivers don't receive new requests.
6. **Request Expired** — Unanswered requests time out and get reassigned.
7. **Response Failure** — A network issue shows an error notification.

## FR-3.4 — Administrator

As an administrator, I want to monitor all ride requests and statuses, so I can keep things running smoothly.

1. **View All Requests** — Every request shows up with live status.
2. **Filter Requests** — Filter by status, user, or date.
3. **No Matches** — An empty filter result shows a simple message.
4. **Unauthorized Action** — Blocked and logged.
5. **Data Failure** — A system issue shows a clear error.

---

# FR-4: Passenger Queue System

## FR-4.1 — Passenger: Joining Queue

As a passenger, I want to join a queue when no vehicle's available, so I get a fair shot at the next one.

1. **Join Queue** — Joining assigns a token and position.
2. **Vehicle Becomes Available** — If one opens up before joining finishes, the passenger is offered it directly.
3. **Already in Queue** — Duplicate entries aren't allowed.
4. **Invalid Location** — Unsupported pickup points can't join the queue.
5. **Queue Closed** — Temporarily closed queues reject new entries.
6. **Join Failure** — A network issue prompts the passenger to try again.

## FR-4.2 — Passenger: Priority Queue Request (renamed from "Emergency Priority" to avoid confusion with FR-12, Report Emergency — this feature is about queue position, not an active safety alert)

As a passenger, I want to request priority in the queue for a genuine emergency (medical, academic) by submitting proof, so I get moved up fairly.

1. **Request Approved** — Valid proof grants higher priority immediately.
2. **Pending Review** — If admin checking is needed, the passenger is told approval is pending. (Open issue: no review-time target is defined yet — see Section 6.)
3. **Request Rejected** — Invalid or weak proof is rejected with a reason.
4. **Upload Failure** — A failed document upload prompts a retry.
5. **Duplicate Request** — Only one active priority request is allowed at a time.
6. **Processing Failure** — A system issue shows an error.

## FR-4.3 — Driver

As a driver, I want to see the queue and token numbers at my stand, so I can pick up the right passengers fairly.

1. **View Queue** — Waiting passengers at the driver's location are shown clearly.
2. **Assign Seats** — Assigning seats updates queue positions automatically.
3. **No One Waiting** — An empty queue shows a simple message.
4. **Passenger No-Show** — If someone doesn't respond, the driver moves to the next person in line.
5. **Limited Seats** — Only as many passengers as there are seats get assigned.
6. **Queue Changes Mid-Assignment** — The list refreshes before the assignment finishes.
7. **Assignment Failure** — A network issue shows an error.

## FR-4.4 — Administrator

As an administrator, I want the queue managed first-come first-served, with seats assigned automatically as vehicles arrive, so it stays fair.

1. **Manage Queue** — Passengers are ordered by the rules, with seats assigned automatically.
2. **Priority Requests** — Verified priority requests jump ahead per policy.
3. **Empty Queue or Vehicle** — No one waiting, or not enough seats, means remaining passengers stay queued.
4. **Data Conflict** — Duplicate or inconsistent records block assignment until fixed.
5. **Ineligible Passenger** — Anyone who cancelled or went inactive is dropped from the process.
6. **System Failure** — Logged, with the admin notified.

---

# FR-5: View Fare

## FR-5.1 — Passenger

As a passenger, I want to check the fare between my pickup and destination, so I know the right price before booking and don't get overcharged.

1. **View Standard Fare** — Pick pickup and destination; the official fare shows up.
2. **Compare Fares** — Private vs. shared ride fares shown side by side.
3. **Offline Access** — No internet? The last downloaded fare chart still works.
4. **Invalid Route** — An unsupported route prompts the passenger to pick a valid one.
5. **No Fare Available** — If a route has no set fare, the passenger is told.
6. **Reporting Overcharging** — A passenger can report a driver who asks for more than the listed fare, right from the app.
7. **Fare Service Down** — An error shows if fares can't load, with a retry option.

## FR-5.2 — Driver

As a driver, I want to follow the official fare chart, so every ride is priced fairly and consistently.

1. **View Official Fare** — Select pickup/destination to see the fare, and show it to the passenger before starting.
2. **Fare Updates** — The driver's copy syncs automatically whenever the chart changes.
3. **Offline Access** — No internet means the last downloaded chart still applies.
4. **Invalid Route** — An unlisted route blocks fare confirmation.

## FR-5.3 — Administrator

As an administrator, I want to manage the fare chart, so calculations stay accurate.

1. **Add/Update/Remove Fares** — New routes can be added, existing ones edited, outdated ones removed.
2. **Publish Updates** — Changes sync to everyone once published.
3. **Validation** — Duplicate routes or bad values are rejected automatically.
4. **Monitor Complaints** - Fare-related complaints can be reviewed directly.

# FR-6: Join Shared Ride

## FR-6.1 — Passenger: Joining

As a passenger, I want to join a shared ride, so I save money and time traveling with others going my way.

1. **Search Shared Rides** — Pick a route; available shared rides show up.
2. **View Ride Details** — See driver, seats left, fare, pickup spot, and estimated time before deciding.
3. **Join Ride** — Joining gives instant confirmation if seats are open.
4. **No Ride Available** — The passenger can start their own request instead.
5. **Ride Full** — The passenger is told plainly if all seats are taken.
6. **Cancel Booking** — A seat can be freed up anytime before the ride starts.
7. **Rate or Report** — After the ride, the passenger can rate the driver or flag issues.

## FR-6.2 — Passenger: Ride Creator

As a passenger, I want to start a shared ride request, so others heading my way can join in.

1. **Create Request** — Set pickup, destination, and time to open a new ride.
2. **Edit Details** — Changes can be made before anyone joins.
3. **Duplicate Detection** — If a similar ride already exists, the system suggests joining that one instead.
4. **Expiration** — No takers within a set time closes the request automatically.
5. **Cancel Ride** — The creator can cancel anytime before departure.
6. **Notify Everyone** — Any change or cancellation instantly reaches everyone who joined.

## FR-6.3 — Driver

As a driver, I want to manage shared ride requests, so I can fill seats efficiently.

1. **View Requests** — See pending shared ride requests.
2. **Accept/Reject** — Accept the right ones, reject the rest.
3. **Auto-Updating Seats** — Seat counts adjust automatically as people join or drop out.
4. **No-Show Handling** — A no-show passenger can be removed from the booking.
5. **Cancel Ride** — Cancelling notifies every booked passenger immediately.

## FR-6.4 — System

1. **Route Matching** — Passengers heading similar directions get matched together.
2. **Seat Allocation** — Seats are assigned automatically.
3. **Overbooking Prevention** — No vehicle ever takes more passengers than it can hold.
4. **Notifications** — Bookings, cancellations, and updates all trigger alerts.
5. **Complaint Handling** — Complaints tied to shared rides can be reviewed.
6. **Reporting** — Usage, occupancy, and cancellation data can be pulled into reports.

---

# FR-7: Update Vehicle Status

## FR-7.1 — Driver

As a driver, I want to mark myself Available or Busy, along with my current stand, so passengers know if I can take a ride. While Busy, I want my route visible so others can join if there's room.

1. **Go Available** — Selecting "Available" and a stand updates instantly for passengers.
2. **Go Busy** — Switching to Busy requires picking the route; the system shows that route and remaining shareable seats.
3. **Back to Available** — Switching back at a new stand updates both status and location; the driver becomes bookable again.
4. **Missing Stand** — Trying to go "Available" without picking a stand is rejected with a message asking for one.
5. **Blocked Assignment** — A full, Busy driver never receives new requests.
6. **Network Failure** — If a status update fails to save, the last confirmed status stays, with a retry option.

## FR-7.2 — Administrator

As an administrator, I want to see and update every vehicle's status (Active, Under Maintenance, Inactive), so only working vehicles get assigned rides.

1. **Mark Under Maintenance** — Selecting this status removes the vehicle from assignment immediately.
2. **Reactivate** — Switching back to Active makes it eligible again.
3. **Filter by Status** — Filtering confirms inactive vehicles never show up in active assignments.
4. **Vehicle Not Found** — Updating a deleted vehicle returns a "not found" error.
5. **Unauthorized Attempt** — Anyone without admin rights is denied, with no changes made.

---

# FR-8: Submit a Complaint

## FR-8.1 — Passenger

As a passenger, I want to file a complaint about a ride, driver, or service issue, so it gets looked into, and I want to see what's been done about it.

1. **Submit Complaint** — Fill in category, related ride, and description; saved with a unique ID, timestamp, and confirmation.
2. **View History** — "My Complaints" shows full history and current status (Under Review, Resolved, etc.).
3. **General Complaint** — Complaints don't have to be tied to a specific ride.
4. **Missing Fields** — Leaving out required info blocks submission and highlights what's missing.
5. **Unauthorized Access** — Viewing someone else's complaint history is denied.
6. **Network Failure** — A dropped connection means the complaint isn't saved; the passenger is asked to retry.

## FR-8.2 — Driver

As a driver, I want to report a passenger or an issue from a trip, so it gets handled fairly.

1. **Submit Complaint** — Pick a topic (e.g., route issue), submit, and get a unique ID and confirmation.
2. **Track Status** — The driver can check back and see it move to Under Review or Resolved.
3. **Duplicate Detection** — A second complaint for the same trip/issue is flagged for confirmation first.
4. **Service Unavailable** — If the complaint system is down, nothing partial is saved — just a clear error.

## FR-8.3 — Administrator

As an administrator, I want to review and manage complaints, so I can investigate and act on them.

1. **Review and Update** — Opening a complaint and marking it "Under Review" logs the change and shows it to the complainant.
2. **Resolve** — Marking one "Resolved" with notes updates the complainant's history.
3. **Dismiss** — Invalid complaints are marked "Dismissed" with the reason kept on record.
4. **Invalid Status Attempt** — Setting a status outside the allowed list is rejected.
5. **Unauthorized Attempt** — Non-admins can't change complaint status.
6. **Reopening Required** — A closed complaint can't be edited without explicitly reopening it first.

# FR-9: Receive Notifications — Priority: Must

## FR-9.1 — Passenger

As a passenger, I want alerts when my ride is accepted or rejected, my queue spot changes, a vehicle is assigned, a priority queue request is approved, or a shared ride updates, so I always know what's going on.

1. **Event Notifications** — Each event above triggers a notification, all saved to history.
2. **Delivery Failure** — Failed deliveries show an error and get logged.
3. **Inactive Accounts** — Invalid or inactive accounts simply don't receive anything.

## FR-9.2 — Driver

As a driver, I want alerts for new ride requests, cancellations, and complaints filed against me, so I can respond quickly.

1. **Event Notifications** — All three trigger alerts, saved to the driver's history.
2. **Delivery Failure** — Failures get logged.
3. **Unauthorized Access** — Only the driver can see their own notifications.

## FR-9.3 — Administrator

As an administrator, I want to manage and monitor notifications across the system, so everyone gets timely updates.

1. **View Logs** — Notification logs are viewable anytime.
2. **Announcements** — System-wide announcements can be published directly.
3. **Delivery Tracking** — Delivery status is tracked and kept for auditing.
4. **Retrieval Failure** — A data issue shows a clear error; unauthorized changes are blocked and logged.

---

# FR-10: View Trip History

## FR-10.1 — Passenger

As a passenger, I want to see my past trips — pickup, destination, fare, driver, ride type, status — and filter by date or destination, so I can look things up easily.

1. **View History** — Trip history shows all past trips with full details after login.
2. **Filter** — Filter by date or destination.
3. **Auto-Update** — Newly finished trips are added automatically.
4. **No Trips** — An empty history shows "No trip history available."
5. **Load Failure** — A clear error shows if history can't load.
6. **Unauthorized Access** — One passenger can never see another's history.

## FR-10.2 — Driver

As a driver, I want to see my trip history — passengers carried, seats filled, fares collected, linked complaints — so I can track my performance and earnings.

1. **View Records** — Completed trips show all relevant details, plus any linked complaints.
2. **Filter** — Filter by date or route.
3. **Load Failure** — Errors are shown clearly; unauthorized access attempts are logged.

## FR-10.3 — Administrator

As an administrator, I want accurate trip records for everyone, including queue and emergency rides, plus reports by vehicle, route, or time period, for audits and planning.

1. **System-Wide View** — All trip types (regular, shared, queue, emergency) are tracked.
2. **Reporting** — Reports can be generated by vehicle, route, or period.
3. **Data Retention** — Records are kept for auditing. (Open issue: exact retention period not yet defined — see Section 6.)
4. **Failures** — Retrieval errors and unauthorized edits are both blocked and logged.

---

# FR-11: Manage Vehicles & Drivers

## FR-11.1 — Passenger

As a passenger, I want to see my driver's name, photo, and vehicle details once my ride is accepted, so I can spot the right vehicle and feel safe boarding.

1. **View Assigned Driver** — Acceptance triggers a display of driver name, photo, vehicle type, color, and plate number.
2. **Info Unavailable** — If details can't load yet, the passenger is told to wait while it refreshes.
3. **Network Failure** — A retry option shows up if loading fails.

## FR-11.2 — Driver

As a driver, I want to see my assigned vehicle's details on my dashboard, so I know I'm driving the right one.

1. **View Vehicle** — Plate number, type, capacity, and registration all show on the dashboard.
2. **No Vehicle Assigned** — The driver is clearly informed if nothing's assigned yet.
3. **Load Failure** — An error with a retry option shows if info can't load.

## FR-11.3 — Administrator

As an administrator, I want to add, edit, and remove vehicle and driver profiles from one place, so the fleet stays accurate.

1. **Add Record** — Valid info is saved as a new entry.
2. **Update Record** — Existing profiles can be edited and saved.
3. **Delete Record** — Inactive or old records can be removed, updating the registry immediately.
4. **Duplicate Plate** — Registering a plate that already exists is rejected.
5. **Invalid Info** — Incomplete driver details block the update and highlight what's missing.
6. **Database Failure** — A failed save keeps the old data intact, with an error and retry option.

---

# FR-12: Report Emergency

## FR-12.1 — Passenger

As a passenger, I want to press an Emergency button during a trip if something goes wrong, so the administrator knows my location and can get me help fast.

1. **Report Emergency** — Pressing the button sends the passenger's location (or last known stand, if location isn't available), trip details, and identity straight to the administrator.
2. **No Internet** — Offline attempts fail to send, with a retry option offered.
3. **No Active Trip** — Reporting an emergency without an ongoing trip is rejected.

## FR-12.2 — Driver

As a driver, I want to trigger an emergency alert during a trip — breakdown, accident, medical issue — so help gets dispatched.

1. **Send Alert** — Activating it sends location, vehicle, and trip info to the administrator immediately.
2. **Failed Transmission** — A network issue blocks delivery, with a retry option shown.
3. **No Active Trip** — The feature only works during an active trip; otherwise it's rejected.

## FR-12.3 — Administrator

As an administrator, I want instant emergency alerts on my dashboard, with location, trip, and contact info, so I can coordinate a response.

1. **Receive Alert** — A prominent alert shows contact info, location, and trip details. (Open issue: no target response/acknowledgment time is defined yet — see Section 6, since this is a safety-critical feature.)
2. **Coordinate Response** — The administrator can contact emergency services or support and log the response.
3. **Details Unavailable** — If related info can't load, the admin is told, and it's logged.
4. **Connection Failure** — The system retries reconnecting and notifies the admin once it's back up.

# 5. Non-Functional Requirements

## 5.1 Performance

- **NFR-1.1:** The system should comfortably handle roughly 100 concurrent users, given it's running on a single server for now. (Estimate — confirm and lock this number with the team before writing performance test cases.)

- **NFR-1.2:** Everyday actions — requesting a ride, checking a fare, seeing available vehicles — should feel quick, targeting a response within a few seconds even on a slower connection. (Same note: "a few seconds" should be pinned to an exact number, e.g. 3 seconds, before testing.)

- **NFR-1.3:** Response times may increase during busy periods (right after classes, exam season), since there's no auto-scaling in place yet.

---

## 5.2 Safety

- **NFR-2.1:** Ride, queue, and fare actions must complete cleanly — no double bookings, no overbooked vehicles, no lost queue spots.

- **NFR-2.2:** If a complaint or emergency report fails partway through, it must not leave behind a half-saved record.

- **NFR-2.3:** Regular backups must be in place so trip, fare, and complaint data isn't lost to a crash or mistake.

- **NFR-2.4:** The system should follow relevant data protection laws and university policy. (Open issue: which specific laws/policies apply hasn't been named yet — see Section 6.)

---

## 5.3 Security

- **NFR-3.1:** Passwords are always hashed, never stored as plain text. OTPs expire quickly and are handled securely.

- **NFR-3.2:** Too many failed logins temporarily lock the account (see FR-1.1.4).

- **NFR-3.3:** All data moving through the system is encrypted in transit (SSL/TLS).

- **NFR-3.4:** Each role only sees what's relevant to them — a passenger can't view someone else's trip history or complaints.

- **NFR-3.5:** Admin actions (status changes, resolving complaints, editing fleet records) are logged, so there's always an audit trail.

---

## 5.4 Software Quality Attributes

### Availability

- **NFR-4.1:** Running on one server for now, the system should stay up during normal operating hours, with any planned downtime communicated ahead of time.

- **NFR-4.2:** There should be a simple manual process to restart or recover the system if it goes down, since there's no automatic failover yet.

### Usability

- **NFR-4.3:** Booking a ride, checking a fare, or updating status should take just a few taps — nothing complicated.

- **NFR-4.4:** The driver's screen especially must stay simple, with large buttons that work well on basic phones.

- **NFR-4.5:** Error messages should say what happened and, ideally, offer a way to try again.

### Reliability

- **NFR-4.6:** If the connection drops, the app must not fail silently — it should show the last known info, flagged as possibly outdated.

- **NFR-4.7:** Nothing should be left half-done. Whether it's a login, a complaint, or an emergency alert, the user should always get a clear success or failure result.

### Maintainability

- **NFR-4.8:** The system should be built in a modular way, so one feature (like fares or complaints) can be updated without breaking everything else.

- **NFR-4.9:** Code should be documented well enough that a future maintenance team can actually work with it.

### Portability

- **NFR-4.10:** The system must work smoothly on Chrome and Firefox, and look right on desktop, tablet, or phone, without needing a separate mobile app.

