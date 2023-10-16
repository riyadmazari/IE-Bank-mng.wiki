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
- [Specify algorithms and rules].

## Sources of Inputs:
- User interface submissions, backend API calls.

## Range of Input Validity and Validation:
- Accepted HTTP requests, currency validation.

## Processing Requirements:
- Error handling, database operations handling.

## Outputs Required:
- Error messages, corresponding UI updates.

# 5. Interface Requirements

## Major Interfaces:
- Frontend UI (Vue.js), RESTful API (Flask), Database (PostgreSQL via Flask-SQLAlchemy), Azure Cloud, GitHub, Testing (Pytest).

## Descriptions of Each Interface:
[Provide detailed descriptions].

# 6. Non-Functional / Operational Requirements

## Non-functional Requirements:
- [List non-functional requirements].

## Maintenance and Support:
- Comprehensive documentation for reference.
- Introduction of new features and functionalities.
- Accessibility from multiple regions for availability and low latency.

# 7. Software Modeling

## Use Case and Sequential Model

[Insert Use Case and Sequence diagrams as described].

## Class Model:
The class model includes the Account class with attributes [List attributes].

## Database Modeling:
The database stores the Account class with attributes [List attributes].

# 8. Software Quality Assurance (SQA) Requirements

## Test Plan

### Testing Approach:
Overview of the plan for testing the entire system involves [provide an overview].

### Testing Tasks to be Performed:
List of tasks enabling resource and time decisions include [list tasks].

### Responsible Individuals or Organizations:
[Mention responsibilities].
