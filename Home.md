## Introduction

IE Bank Corp is currently undergoing a series of upgrades aimed at improving its functionality, scalability, and user experience. The primary motivation for this update stems from business analysts' request for enhanced features that better align with the current needs of account holders and internal bank processes. Additionally, technical debt accumulated in previous iterations needs to be addressed to maintain optimal system performance and security.

The most critical features introduced in this update include:

 - The addition of a homepage accessible at the root URL of the web application.
 - A new field in the bank account data—“Country”—which allows users to specify the country when creating new accounts.

These improvements and features aim to:

 - Streamline the account management process for users by enhancing the user interface and the backend API.
 - Improve data accuracy and completeness, especially concerning international clients by incorporating account location data.
 - Enable better monitoring and quality control through enhanced testing and deployment processes.

This upgrade is part of a strategic initiative to modernize the existing infrastructure. By utilizing technologies such as Flask for the backend and Azure for monitoring and deployment, the project seeks to offer a robust, scalable, and maintainable platform. Furthermore, the introduction of the User Acceptance Testing (UAT) environment ensures that the product can be rigorously tested before being deployed to production, reducing potential risks associated with new releases.

## Assumptions and Constraints
### Assumptions

The successful development, deployment, and operation of the upgraded Bank Account Management System is based on several key assumptions. These assumptions pertain to resources, technology, and personnel, all of which are critical to the project's success. Should any of these assumptions change, the project's specific requirements may need to be re-evaluated.

 - Availability of a Hardware/Software Platform:
It is assumed that the current cloud infrastructure, particularly Microsoft Azure, will continue to be available and accessible throughout the development lifecycle. This includes access to Azure’s services, such as the Application Insights tool for monitoring and the UAT environment for testing.

 - Developments in Technology:
The project assumes that there will be no major disruptions or backward-incompatible updates in the core technologies being used, such as Flask, SQLAlchemy, SQLite, and Node.js. The availability of up-to-date versions of these technologies is crucial to maintaining compatibility and security in the software.

 - Availability of Personnel:
It is assumed that key personnel, such as developers, business analysts, IT support, and project managers, will be available throughout the project. Additionally, the assumption is that they will have the necessary skills and expertise in the required technologies (e.g., Git, Azure, Flask, Python, and SQL).

 - Availability of Specific Equipment:
The development team assumes that each team member will have access to necessary hardware, including computers with compatible operating systems, development environments (e.g., Visual Studio Code), and network access for collaboration tools such as GitHub. Testing environments such as UAT will also be assumed to be available for integration testing.

 - User Acceptance Testing (UAT) Environment Stability:
It is assumed that the UAT environment will mimic the production environment with minimal deviations to ensure testing accuracy. Any disruptions or configuration differences in UAT could impact the accuracy of testing results and the timeline for production deployment.

 - No Significant Changes in Business Requirements:
The project assumes that the business requirements defined by the business analysts (such as adding a "Country" field and creating a homepage) will remain consistent throughout the project lifecycle. Any significant changes may require rework of the current development plans.

### Constraints

The development of the upgraded Bank Account Management System is subject to several constraints that limit the design alternatives available to the development team. These constraints must be considered throughout the project to ensure that the solution meets business and technical requirements while complying with external factors.

 - Standards (including hardware and software) Imposed on the Solution:
The solution must comply with existing banking industry standards for data security, particularly regarding account information storage and transmission. Additionally, the project is constrained by the use of the existing PostgreSQL database, which limits database design flexibility and may require optimizations to align with current schema configurations.

 - Schedule:
The project is expected to follow a strict schedule, with milestones defined by the IT director and business analysts. The User Acceptance Testing (UAT) environment must be available and fully functional before the final production deployment, placing a hard deadline on development and testing phases. Any delays in the schedule may impact subsequent project activities, such as deployment and training.

 - Budget:
While the specific budget constraints are not provided, it is assumed that the project is working within a predefined financial framework that limits the scope of additional software licenses, third-party services, or external consultations. The project team must rely on the tools and technologies already available within the organization (e.g., Azure, GitHub, Flask, and SQLite).

 - Preferred Software Programming Language(s):
The existing system is developed using Python, specifically using the Flask framework for the backend API. This limits the flexibility of the development team to choose alternative languages or frameworks, as the updated components must integrate seamlessly with the existing infrastructure. Python must remain the primary language for new features, and any deviation would require extensive rework of the current system.

 - Required Development Tools:
Development must be conducted using the following tools as per company policy:

   - Git and GitHub for version control and collaboration,
   - Visual Studio Code as the primary Integrated Development Environment (IDE),
   - Azure for hosting, monitoring (Azure Application Insights), and deployment. Any deviation from these tools is not permitted, as they align with the organization’s established workflows.

 - Handling of Security Requirements:
Due to the sensitivity of financial data being handled (e.g., account information, user credentials, and account transactions), the system must comply with strict security protocols. This includes encryption of data in transit and at rest, secure authentication mechanisms, and adherence to privacy regulations such as GDPR (General Data Protection Regulation) and PCI DSS (Payment Card Industry Data Security Standard). These security requirements limit the design flexibility when it comes to data storage, transmission, and user access control.

 - Potential Risks:
Risks that could affect the project include:

   - Delays in the availability of key personnel, which could affect the project timeline.
   - Unexpected technological updates (e.g., deprecation of certain libraries or APIs used in Flask or SQLAlchemy) that may require the team to allocate additional time for compatibility updates.
   - Security vulnerabilities discovered in third-party libraries or tools used in the project could lead to delays for remediation.

- Policy and Regulation:
The software must adhere to all internal banking policies and external regulatory frameworks, particularly those related to cybersecurity, data protection, and financial operations. Regulatory compliance is critical, and failure to meet these obligations can result in significant legal and financial repercussions for the organization. This limits the development team’s ability to use certain tools or design alternatives that might compromise data security or violate regulations.

## General System Description
### System Context
### Infrastructure Architecture Design
### Environments Design
### Release Strategy

## Functional Requirements

## Non-functional Requirements
### Security
### Availability and Reliability
### Recoverability
### Business Continuity
### Cost Management
### System Maintenance and Support

## Software Modelling
### Use Case and Sequential Model
### Entity Relationship Diagram
### Data Flow Diagram

## Software Quality Assurance (SQA) Requirements
### Test Plan

