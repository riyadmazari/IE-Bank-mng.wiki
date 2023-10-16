# 1. Introduction

## Product Description

### Purpose:
The software is developed to improve IE Bank Corp's account management system, addressing deficiencies for a more user-friendly banking experience. Key features include command support, additional user information, UAT environment, application monitoring, and GitHub workflows.

### Objectives:
- Enhance user experience and introduce supplementary fields.
- Implement industry best practices.
- Establish a resilient workflow and monitoring system.
- Facilitate a smooth transition from UAT to production.

# 2. Constraints

## Limiting Factors:

### Standards:
Deployment is on Microsoft Azure, using GitHub Actions for CI/CD.

### Schedule:
Fixed deadline of October 15th, 2023.

### Budget:
Operates within predefined limits.

### Programming Languages:
Vue.js for the front end, Python (Flask) for the backend.

### Development Tools:
Vue.js, Python (Flask), GitHub Actions.

### Security Requirements:
Compliance with Azure's security protocols.

## Potential Risks:
- Technical challenges in integrating Azure services.
- Potential budget overruns.
- Unforeseen issues with third-party libraries or services.

## Policy and Regulation:
Compliance with relevant policies and regulations.

# 3. General System Description

## System:

### IE Bank System Project Overview

The IE Bank System project is dedicated to improving an existing banking software. The software integrates a diverse set of technologies to form a comprehensive banking system. It is important to note that this project is part of a larger system, leveraging various services provided by Azure.

### Components:

#### Azure Platform:

Microsoft's Azure, a cloud computing platform, is a vital element in this project. It is employed for hosting the application, deploying resources, and integrating various services.

#### Database:

For structured data storage and retrieval, PostgreSQL is utilized within the Azure environment.

#### Back End:

The server-side logic and functionality of the application are developed using Python, specifically the Flask framework. This component handles requests from the front end, processes data, and interacts with the database.

#### GitHub:

GitHub, a web-based platform for version control and collaboration, is instrumental in managing and tracking changes to the project's codebase. It is used for version control, issue tracking, and collaboration.

#### Front End:

Vue.js is employed to develop the user interface. It is responsible for presenting information and facilitating user interactions.

## System Collaboration

These components collaborate seamlessly to shape a robust banking software system. Together, they ensure smooth operation, effective data management, and a user-friendly interface.


# 4. Functional Requirements

## High-level Business Functions:
- Addition of new users, updating user information, retrieval, and deletion.

## Engineering Algorithms and Business Rules:
- Addition of a "Country" field, creation of a Welcome page and an app monitoring insights.

## Sources of Inputs:
- User interface submissions, backend API calls.

## Range of Input Validity and Validation:
- Accepted HTTP requests, GET, PUT, POST, DELETE and currency can only be $ or €.

## Processing Requirements:
- Error handling, database operations handling.

## Outputs Required:
- Error messages, corresponding UI updates.

# 5. Interface Requirements

## Major Interfaces:
- #### Frontend UI (Vue.js):
This interface plays a pivotal role in conveying information to users and facilitating their engagement with the application. It encompasses components, pages, and views meticulously crafted using Vue.js.
- #### RESTful API (Flask):
The backbone of communication between the frontend and backend, this interface defines endpoints and methods (GET, POST, PUT, DELETE). It empowers the frontend to dispatch requests to the backend and seamlessly receive responses.
- #### Database (PostgreSQL via Flask-SQLAlchemy):
Operating as a bridge between the backend and the PostgreSQL database, this interface manages interactions. It includes executing queries, retrieving and storing data, and manipulating information.
- #### Azure Cloud:
Responsible for orchestrating interactions with the Azure cloud platform, this interface handles resource deployment, configuration management, and taps into various Azure services to ensure seamless operation.
- #### GitHub:
Functioning as a hub for version control and collaboration, this interface enables developers to engage with the codebase. It facilitates tasks such as creating branches, submitting pull requests, and merging changes to enhance collaborative development.
- #### Testing (Pytest):
Dedicated to ensuring the software's integrity, this interface serves as a platform for unit testing. It employs test cases, fixtures, and assertions to validate that the code aligns with specified criteria, ensuring robust functionality.

# 6. Non-Functional / Operational Requirements

## System Maintenance, Support, and Availability

### Maintenance

To oversee changes to the codebase, a robust version control system (GitHub) will be implemented. This ensures systematic documentation of updates and modifications, allowing for easy reversals if needed.

As the project progresses, new features and functionalities may be introduced to adapt to evolving requirements or user preferences. This could entail upgrading existing components or integrating additional modules to augment the system's capabilities.

### Support

In-depth documentation will be consistently upheld, serving as a valuable reference for ongoing and future development endeavors.

### Availability

To guarantee accessibility and minimize latency, the application will be accessible from multiple regions.

### Maintenance and Support:
- Comprehensive documentation for reference.
- Introduction of new features and functionalities.
- Accessibility from multiple regions for availability and low latency.

# 7. Software Modeling

## Class Model:
The class model includes the Account class with attributes: account_name, account_country, account_number, account_balance, account_currency, account_status.

## Database Modeling:
The database stores the Account class with the same attributes.

# 8. Software Quality Assurance (SQA) Requirements

## Test Plan

### Testing Approach:
Our testing strategy aligns with application requirements, ensuring quality and reliability of new features. Using unit and functional tests, we evaluate system routes and properties within the Account class. Tests run automatically in the backend workflow, and successful completion depends on passing all tests.

### Testing Tasks to be Performed:
#### Functional Tests:
##### Retrieving an account by ID
*Steps*
1. **GIVEN** a Flask application
2. **WHEN** the '/accounts' page is requested (GET)
3. **THEN** check the response is valid

##### Deleting an account
*Steps*
1. **GIVEN** a Flask application
2. **WHEN** the '/accounts' page is posted to delete (DELETE)
3. **THEN** check the response is valid

##### Updating an account
*Steps*
1. **GIVEN** a Flask application
2. **WHEN** the '/accounts' page is posted to (PUT) with a name
3. **THEN** check the response is valid

##### Creating an account
*Steps*
1. **GIVEN** a Flask application
2. **WHEN** the '/accounts' page is posted to (POST)
3. **THEN** check the response is valid

#### Unit Tests

##### Creating an Account
*Steps*
1. **GIVEN** an Account model
2. **WHEN** a new Account is created
3. **THEN** check the name, account_number, balance, currency, status, and created_at fields are defined correctly

##### Account Representation
*Steps*
1. **GIVEN** an Account model
2. **WHEN** a new Account is created
3. **THEN** check the __repr__ method is defined correctly

##### Account Deactivation
*Steps*
1. **GIVEN** an Account model
2. **WHEN** a new Account is created
3. **THEN** check the __deactivate__ method is defined correctly