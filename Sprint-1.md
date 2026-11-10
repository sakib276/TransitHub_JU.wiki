# Sprint 1 Wiki

## Sprint Information

| **Project** | TransitHub_JU |
|-------------|---------------|
| **Sprint** | Sprint 1 |
| **Duration** | 22-08-2026 → 27-08-2026 |
| **Status** | In Progress |

---

# Sprint 1 Planning Meeting

**Date:** 22-08-2026 (Saturday)

**Time:** 10:00 PM – 10:30 PM

**Location:** Google Meet

### Attendees

- BA — Busrana Alme
- NS — Nazmus Sakib
- AT — Anika Tasnim
- AA — Anika Akter
- ND — NoUrin Dina
- ST — Sayma Tasnim

**Chair:** ND

**Note Takers:** BA, NS

---

## Meeting Decisions

- Finalized Sprint 1 objectives and expected deliverables.
- Prioritized the features to be implemented in Sprint 1.
- Agreed to assign individual development tasks through feature branches.
- Confirmed the use of a common project structure before feature development.

---

## Action Items

- [x] Review project requirements and Sprint 1 backlog.
- [x] Assign development tasks and responsibilities.
- [x] Set up GitHub workflow and development environment.
- [ ] Begin implementing the selected Sprint 1 features.
- [ ] Update the project Wiki with Sprint 1 progress.
- [ ] Complete Sprint 1 by the agreed deadline.

---

# Sprint 1 Feature Assignment

> **To be completed by the team.**

| Member | Feature |
|---------|----------|
| AT |Ride Request |
| AA |Update Vehicle Status|
| BA | Login and Registration |
| ND |Receive Notifications |
| NS | View fare|
| ST |Manage drivers and vehicles |

---

# Scrum Daily Meeting 1 Summary

## AT

**What I did**

- Created my individual feature branch.
- Set up the initial frontend and backend project structure to establish the development environment.
- Reviewed the project Wiki for coding standards, documentation guidelines, and testing tools.

**Problems faced**

- Designing a clean and scalable folder structure that would minimize merge conflicts during team integration.

**What I will do**

- Develop unit tests using **Vitest** following the TDD approach.
- Begin developing the frontend components and pages.
---

## AA

**What I did**

- Selected the **Update Vehicle Status** feature.
- Created a dedicated Git branch for feature development.
- Reviewed the SRS to understand feature requirements.
- Collaborated with the team to finalize a common folder structure.
- Organized the project structure for individual feature development.

**Problems faced**

- Difficulty deciding on a GitHub/project structure that would support smooth collaboration and feature-wise development.

**What I will do**

- Continue implementing the Update Vehicle Status feature.
- Coordinate with teammates to maintain consistency across the project.

---

## BA

**What I did**

- Planned the overall project structure.
- Reviewed coding standards, architectural patterns, documentation practices, and testing tools.

**Problems faced**

- Integrating the selected development tools and project rules into a practical implementation plan.

**What I will do**

- Create the common base structure in the `main` branch.
- Pull the updated `main` branch and continue development using individual feature branches.

---

## ND

**What I did**

- Reviewed the SRS, database schema, coding standards, JSDoc guidelines, and feature-based MVC architecture.
- Created an individual feature branch for the **Receive Notification** feature.
- Planned the frontend structure for the notification module.

**Problems faced**

- Difficulty fetching the latest GitHub updates after creating the feature branch.
- Mapping the notification UI to the existing database schema without introducing unsupported fields.
- Some UI elements were not yet represented in the database design.

**What I will do**

- Develop the Notifications page and reusable Notification Card components.
- Use mock notification data during the initial development phase.
- Keep the implementation consistent with the current database structure.

---

## NS

**What I did**

- Created an individual GitHub branch.
- Set up the initial project files and configurations.
- Reviewed and planned the project structure.

**Problems faced**

- Uncertainty about the project structure and where different files and components should be organized.

**What I will do**

- Begin frontend development.
- Continue organizing folders and components while implementing the UI.

---

## ST

**What I did**

- Selected the **Manage Vehicles & Drivers** feature (FR-11).
- Reviewed FR-11 in the SRS: FR-11.1 (Passenger – view assigned driver), FR-11.2 (Driver – view assigned vehicle), and FR-11.3 (Administrator – manage vehicle and driver profiles).
- Created a dedicated Git branch (`feature/drivers-and-vehicles`) for feature development.

**Problems faced**

- The SRS asks to show the vehicle **color** and describes Rickshaw/Cart vehicles, but the database schema has no color column and only allows **Bus/Shuttle** as vehicle types.

**What I will do**

- Start with **FR-11.1**: build the Assigned Driver page using mock data, with loading, error, and retry states.
- Write unit tests with **Vitest**.

---
# Scrum Daily Meeting 2

## AT

**What I did**

- Refactored the project structure to follow a standard shared architecture.
- Started frontend development of the **Ride Request** feature.
- Developed the initial unit tests using **Vitest** following the TDD approach.

**Problems faced**

- While applying Test-Driven Development (TDD), it was difficult to predict the final frontend implementation, so several tests had to be revised as the UI evolved.

**What I will do**

- Continue developing the frontend for the Driver and Admin Ride Request modules.

---

## AA

**What I did**

- Implemented the **Update Vehicle Status** UI for the Driver according to the SRS.
- Generated JSDoc documentation for the implemented components.
- Applied ESLint to maintain the project's coding standards.
- Tested the basic frontend functionality.

**Problems faced**

- Faced difficulties while working on the backend implementation.
- Had challenges understanding and implementing the Admin-side vehicle status interface.

**What I will do**

- Connect the feature with the database.
- Design and implement the required API endpoints.
- Realign the code with the project coding standards.
- Test the APIs and complete the remaining Admin-side functionality.

---

## ND

**What I did**

- Implemented the initial **Receive Notification** UI.
- Created the Notifications page and reusable Notification Card components.
- Added read/unread states, notification details, and filtering functionality.
- Followed the project's coding and JSDoc standards.

**Problems faced**

- Modified the UI because some design details were unavailable in the Notifications database table.
- Ensured compatibility with the existing project structure.

**What I will do**

- Implement notification retrieval and read-status functionality.
- Test the feature and resolve integration issues.

---

## NS

**What I did**

- Designed and implemented the complete **View Fare** UI following the MVC architecture.
- Implemented role-specific logic for Passenger, Driver, and Administrator modules.
- Applied project coding standards, meaningful naming conventions, and ESLint rules.
- Generated comprehensive JSDoc documentation for components, hooks, and services.
- Completed the frontend implementation of the View Fare feature.

**Problems faced**

- Managing the multi-role file structure and overall state flow was challenging.
- Maintaining strict ESLint compliance together with detailed JSDoc documentation was time-consuming.

**What I will do**

- Design and implement the required REST API endpoints.
- Set up the database schema and backend integration.
- Connect the frontend with backend APIs for dynamic data handling.
- Write unit and integration tests for end-to-end functionality.

---

## BA

**What I did**

- Created the overall project structure in the `main` branch.
- Implemented the initial version of the **Registration** feature.

**Problems faced**

- Designing the project structure following the MVC architecture.
- Creating proper dependencies among project files.
- Applying unit testing to the feature.

**What I will do**

- Implement the **Login** feature.
- Connect the database with the backend.
- Perform unit testing.

---

## ST

**What I did**

- Set up the React (Vite) frontend project (`package.json`, Vite and Vitest configuration) so the frontend skeleton could run and be tested.
- Implemented **FR-11.1 – View Assigned Driver** for passengers: the Assigned Driver page, the driver card (name, photo, vehicle type, plate number), a custom hook, and a mock service.
- Added loading, error, and **retry** states as required by FR-11.1.
- Wrote unit tests with **Vitest** for the driver card and the service.

**Problems faced**

- The frontend skeleton had no Vite project setup, so it could not run or be tested at first.
- There was no backend yet, so the service used mock data with a simulated delay and occasional network failure to test the loading and retry states.

**What I will do**

- Align the feature with the team's shared frontend structure and UI style.
- Keep the feature consistent with the team's database schema.

---

## SM

> *Scrum 2 summary to be added.*

# Scrum Daily Meeting 3

## AT

**What I did**

- Completed all three frontend pages for the **Ride Request** feature: Passenger, Driver, and Admin.
- Performed comprehensive unit testing using **Vitest** with the current hardcoded frontend data and demo form inputs.

**Problems faced**

- Designing an interface that is simple and intuitive for both passengers and drivers.
- Planning a backend database structure that supports collaborative development across team features.

**What I will do**

- Complete the JSDoc documentation.
- Build the backend implementation and required API endpoints.

---

## AA

**What I did**

- Realigned the existing code with the project's coding standards.
- Successfully ran and tested the frontend locally.

**Problems faced**

- Could not establish a connection between the frontend and the database.
- Faced difficulties implementing and integrating the required APIs.

**What I will do**

- Continue connecting the backend with the frontend.
- Implement and integrate the remaining APIs.
- Write and execute tests to verify functionality.

---

## NS

**What I did**

- Fixed and polished frontend issues and UI bugs.
- Conducted testing and executed test cases through the terminal.

**Problems faced**

- Had difficulty understanding the testing setup and interpreting test results.
- Failed to establish the database connection.

**What I will do**

- Troubleshoot and establish the database connection.
- Build the required backend APIs.
- Integrate the backend with the frontend.
- Test the backend endpoints.

---

## BA

**What I did**

- Improved the Registration feature.
- Added documentation.
- Began implementing the feature using the TDD approach.

**Problems faced**

- Managing multiple development tools simultaneously.
- Missed the deadline for completing the feature.
- Could not push the latest updates.

**What I will do**

- Focus on completing TDD implementation.
- Maintain proper documentation.
- Improve time management.

---

## ND

**What I did**

- Created test cases for the **Receive Notification** feature.
- Tested notification retrieval, read/unread states, filtering, and notification details.
- Added and updated Vitest and React Testing Library tests.
- Fixed issues related to asynchronous API calls and notification state updates.

**Problems faced**

- Some tests failed because the mocked notification data did not match the UI behavior.
- Encountered issues with asynchronous rendering and state updates during testing.

**What I will do**

- Begin the backend implementation.
- Connect the notification feature to the MySQL database.
- Implement REST APIs for retrieving and managing notifications.
- Integrate the backend with the frontend and test the complete workflow.

---

## ST

**What I did**

- Merged the `feature/ride-request` branch to follow the team's shared frontend structure.
- Restyled the Assigned Driver page to match the team's UI layout (header, sidebar, and card style).
- Removed my separate `schema.sql` and `seed.sql` files so the team's database file stays the single source of truth.
- Made the unit tests faster by using fake timers instead of waiting for the mock delay.

**Problems faced**

- The tests were slow because the mock service waited for a real delay before responding.
- Merging the ride request branch changed the shared project structure, so my feature had to be adjusted to it.

**What I will do**

- Build the backend for FR-11.1 with **Express** and **MySQL**, following the team's database schema.
- Replace the mock data with a real API call and connect it to the login feature so each passenger sees their own assigned driver.
- Continue with **FR-11.2** (Driver – view assigned vehicle) and **FR-11.3** (Administrator – manage vehicles and drivers).

---

## SM

> *Scrum 3 summary to be added.*
# Sprint Progress

| Task | Status |
|------|--------|
| Sprint planning completed | ✅ Completed |
| GitHub workflow established | ✅ Completed |
| Common project structure finalized | ✅ Completed |
| Feature implementation started | ✅ Completed |
| Sprint 1 completed | ✅ Completed |