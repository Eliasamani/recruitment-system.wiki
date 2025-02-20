# Architectural Decisions

## Overview
This document outlines the key architectural decisions taken in the development of the Recruitment System. These decisions are subject to updates as the project progresses.

## 1. System Architecture
- **Layered Architecture:** 
    - Backend:
        - config: Config files
        - controller: Rest controllers
        - model: Buisness logic objects and helpers such as exceptions
        - repository: Database repositories for communtication with database
        - security: Security handlers
        - service: Services related to buisness logic
    - Frontend:
        - Reusablecomponent: all components reused accross multiple pages
        - View: Renders the pages
        - Presenter: Handles logic for the pages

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
- **Transaction Management:** Ensured to maintain data integrity, especially when handling applications. Transactional with mandatory propagation on repositories to make sure they are in a service or test with a transaction. Transactional with required propagation on services to make sure it either creates a transaction or takes the transaction from tests. Tests are just default propagation, which according to the documentation should also be required, however these are not important as they will auto rollback when each test is over. Reason for service being required and not requires new is to make sure the tests hold the top transaction to enable this auto rollback

## 4. API & Controllers
- **RESTful API:** Exposes endpoints for user authentication, registration, and job application management.
- **Spring Controllers:** Handle HTTP requests and responses while delegating business logic to services.

## 5. Logging & Error Handling
- **Logging:** Logs to console and app.log in logs folder 
    - INFO: When user does normal actions such as logging in or changing applications
    - WARNING: Something happens which shouldn't normally happen such as trying to log in with wrong password
    - SEVERE: Program errors or trying to access restricted endpoints without authorization

## 6. Testing & CI/CD
- **Unit & Integration Tests:** Written using JUnit for backend services and Jest for frontend components.
- **Continuous Integration:** Automated testing and deployment pipeline to ensure code reliability.
- **Deployment:** Hosted as a cloud application to ensure availability and scalability.

## 7. Code Conventions
- **Class & Variable Names:** Standard Java code conventions, capitalized classes and camel case for variables.
- **Javadoc Comments:** Javadoc Comments for all public definitions.
- **Tab size** 4 spaces for each tab
- **Format** Red Hat formatter for java. Typescript and Javascript language features in vscode for jS

## 8. Version Control Strategy
- **Main Branch (`main`)**: Contains finalized code that is stable and ready for deployment.
- **Development Branch (`development`)**: A branch derived from `main`, where new features are integrated and tested before merging into `main`.
- **Feature Branches (e.g., `security-jwt-auth`, `database-migration`)**: Each new feature or enhancement is developed in its own branch, created from `development`. Once completed and tested, the feature branch is merged back into `development`.

# TODO Describe why we made these decisions.




