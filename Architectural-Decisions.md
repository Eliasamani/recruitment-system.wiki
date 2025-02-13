# Architectural Decisions

## Overview
This document outlines the key architectural decisions taken in the development of the Recruitment System. These decisions are subject to updates as the project progresses.

## 1. System Architecture
- **Layered Architecture:** TODO Describe the layers
- **Backend:** Implemented using Spring Boot to leverage its robust ecosystem for security, database integration, and dependency management.
- **Frontend:** Built with React to create a dynamic and responsive user interface.

## 2. Security
- **Authentication & Authorization:** Implemented using JWT-based authentication with Spring Security.
- **Password Encryption:** BCrypt is used for hashing user passwords to enhance security.
- **Role-Based Access Control:** Two user roles (Recruiter, Applicant) determine access to different system functionalities.
- **CORS Configuration:** Configured to allow frontend-backend communication securely.

## 3. Database Management
- **Database:** PostgreSQL is used for storing data persistently.
- **Data Migration:** Existing data is migrated from the old system to maintain business continuity. (TODO find how to fill empty fields in existing data)
- **Transaction Management:** Ensured to maintain data integrity, especially when handling applications.

## 4. API & Controllers
- **RESTful API:** Exposes endpoints for user authentication, registration, and job application management.
- **Spring Controllers:** Handle HTTP requests and responses while delegating business logic to services.

## 5. Logging & Error Handling
- **Logging:** TODO Decide what to log

## 6. Testing & CI/CD
- **Unit & Integration Tests:** Written using JUnit for backend services and Jest for frontend components.
- **Continuous Integration:** Automated testing and deployment pipeline to ensure code reliability.
- **Deployment:** Hosted as a cloud application to ensure availability and scalability.

## 7. Code Conventions
- **Class & Variable Names:** Standard Java code conventions, capitalized classes and camel case for variables.
- **Javadoc Comments:** Javadoc Comments for all public definitions.

## 8. Version Control Strategy
- **Main Branch (`main`)**: Contains finalized code that is stable and ready for deployment.
- **Development Branch (`development`)**: A branch derived from `main`, where new features are integrated and tested before merging into `main`.
- **Feature Branches (e.g., `security-jwt-auth`, `database-migration`)**: Each new feature or enhancement is developed in its own branch, created from `development`. Once completed and tested, the feature branch is merged back into `development`.

# TODO Describe why we made these decisions.




