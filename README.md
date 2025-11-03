# DisasterAlleviationApp

## Project Overview
This project focuses on developing a **prototype** of the Disaster Alleviation Foundation web application using **C# and ASP.NET Core MVC**. The primary objective of this phase is to implement key features that support disaster reporting, resource donation, and volunteer management, while setting up tools for **version control** and **continuous integration** to streamline development.

---

## Features

### 1. User Registration and Authentication
**User Story:** As a user, I want to create an account so that I can securely log in and access features.

**Tasks:**
- Set up **Azure Active Directory authentication**.
- Implement **registration** and **login forms**.
- Ensure **secure password handling and encryption**.
- Enable **profile management**, including edit profile and reset password.

**Admin User Story:** As an admin, I want to manage user roles so that access control is enforced.

**Tasks:**
- Create an **admin dashboard** for user role assignment.
- Implement **authorization checks** in the backend.

---

### 2. Disaster Incident Reporting
**User Story:** As a community member, I want to submit an incident report so that I can alert the foundation about disasters.

**Tasks:**
- Design and implement a **reporting form**.
- Store incident reports in a **database**.
- Enable **image/file upload** for incidents.

---

### 3. Resource Donation Management
**User Story:** As a donor, I want to donate resources (food, clothing, medical supplies) so that I can support relief efforts.

**Tasks:**
- Create a **donation form** with category selection.
- Store **donation records** in a database.
- Integrate a **donation tracking system**.

---

### 4. Volunteer Management
**User Story:** As a volunteer, I want to register and browse available tasks so that I can contribute to relief efforts.

**Tasks:**
- Design **volunteer registration form**.
- Implement **available task listing**.
- Allow volunteers to **sign up for specific tasks**.

---

## Tools and Setup

### Prerequisites
- [.NET 7 SDK](https://dotnet.microsoft.com/download)
- Visual Studio 2022 or VS Code
- SQL Server / Azure SQL Database
- Azure Active Directory account

### Version Control
- Repository managed with **Git**.
- **Branching strategy**: `main` for production-ready code, `develop` for ongoing development, feature branches for new functionalities.

### Continuous Integration
- **Azure DevOps** pipeline configured for:
  - Building the application
  - Running automated tests
  - Deploying to a staging/test environment

---

## Installation and Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/disaster-alleviation-app.git
   cd disaster-alleviation-app