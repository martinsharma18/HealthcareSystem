# Healthcare System

## Ownership Verification
This project has been migrated from a previous GitHub account. For full ownership details and verification, please see [OWNERSHIP.md](./OWNERSHIP.md).

## About
The **Healthcare System** is a comprehensive management platform designed to streamline medical workflows and enhance the coordination between patients, doctors, and hospitals. Built using **ASP.NET Core MVC** and **Entity Framework Core**, this system provides a robust infrastructure for managing sensitive medical data and scheduling healthcare services.

### Core Features
- **Centralized Patient Management:** Secure storage of patient profiles, including demographic and medical history.
- **Hospital Dashboard:** A dedicated interface for hospitals to manage their medical staff (Doctors) and patient interactions.
- **Appointment Scheduling:** A structured workflow for booking and tracking medical appointments between patients and doctors.
- **Digital Patient Records:** A secure repository for diagnosis, prescriptions, and medical notes, enabling historical tracking of patient health.
- **Role-Based Access Control:** Secure authentication and session management to ensure data privacy and role-specific functionalities.

## What I Learned
Through the development and study of this system, I have gained significant insights into several key areas of software engineering and healthcare technology:

1. **Enterprise Application Architecture:** Learned to implement the **MVC (Model-View-Controller)** pattern to maintain a clean separation of concerns between business logic, data models, and user interfaces.
2. **Object-Relational Mapping (ORM):** Gained proficiency in **Entity Framework Core**, specifically in handling complex relationships (one-to-many) and using database migrations to manage evolving schemas.
3. **Data Integrity and Validation:** Understod the importance of robust data validation using **Data Annotations** and **Regular Expressions** to ensure the accuracy of critical information like Phone Numbers and Citizenship IDs.
4. **Authentication and Security:** Implemented session-based authentication to manage user states and ensure that hospitals and patients can only access authorized data.
5. **Database Optimization:** Recognized the importance of **indexing** (e.g., in Appointment models) to improve query performance in data-intensive environments.
6. **Healthcare Workflow Design:** Analyzed the real-world operational needs of hospitals, leading to the creation of a system that reflects actual medical processes, from patient search to digital record keeping.
7. **Error Management:** Learned modern patterns for UI/UX feedback using `TempData` and `ViewBag`, as well as server-side logging for debugging and audit purposes.

