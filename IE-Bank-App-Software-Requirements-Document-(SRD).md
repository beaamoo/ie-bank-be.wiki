# 1.0 Introduction  
## Product Description  
The Bank Account Management System is being developed to enhance the online banking experience for IE Bank Corp. This software upgrade aims to provide a more user-friendly interface and additional features, improving account management and user interaction. The primary objectives of this project are as follows:

Enhanced User Experience: To create an intuitive, efficient, and aesthetically pleasing web application that is easy for customers to navigate and interact with.

Expanded Functionality: To extend the existing application with new features, including a home page and account creation with additional parameters such as country selection.

## Key Features and Capabilities
Homepage Addition: The upgrade will include a dedicated homepage that serves as the landing page for users. It will offer an overview of key account information and provide easy access to account-related actions.

Account Creation: The upgrade will enable customers to create new bank accounts through the web application. Customers will be able to specify account details, including account name, currency, and country, providing a more customizable and localized experience.

Integration with IE Bank API: The web application will interface with IE Bank's API on the backend to ensure real-time data retrieval and synchronization with the bank's core systems.

PostgreSQL Database: The application will store and manage customer account data in a PostgreSQL database, ensuring data integrity and reliability.

In addition to the existing application's limitations, such as the absence of a dedicated homepage and the inability to specify the account's country, the upgrade also strategically tackles technical debt to enhance the overall maintainability and performance of the application as follows:

Unit and Functional Testing: To maintain code quality and minimize the risk of regressions, unit tests and functional tests will be developed for the backend API code. This will not only ensure the correct functioning of new features but also facilitate future updates and modifications with confidence.

GitHub Flow: The upgrade will adopt the GitHub Flow as the branch-based workflow strategy. This approach promotes collaboration, code review, and robust version control. It enables efficient feature development and bug fixing while maintaining code quality through pull requests and continuous integration.

Azure Application Insights: To proactively monitor the application and identify performance bottlenecks, errors, and user behavior, Azure Application Insights will be integrated. This monitoring solution will provide valuable insights into the application's usage, performance, and reliability, enabling prompt issue resolution and performance optimization.

User Acceptance Testing (UAT) Environment: In order to thoroughly test the application before releasing it to production, a dedicated User Acceptance Testing (UAT) environment will be deployed. This environment will closely mimic the Production Environment, enabling comprehensive testing of new features and configurations. It ensures that the upgrade meets the highest standards of quality and reliability.

The decision to develop this software upgrade is rooted in the need to remain competitive and meet the evolving demands of IE Bank Corp's customer base. The addition of a homepage and account creation functionality with extended attributes, such as the country, aligns with the expectations for a modern online banking experience. Furthermore, the strategic approach to technical debt, comprehensive testing, a streamlined development workflow, application monitoring, and meticulous testing environments underscores the commitment to not only improving customer experience but also ensuring the application's robustness, security, and long-term sustainability.

# 2.0 Team Members
- Performing Organizations and their Responsibilities:
- Project Lead: Beatrice Mossberg
- Title: Software Engineer
- Role: Responsible for overseeing and developing the upgrade to the existing IE Bank Account Management Application.

- Original Developer: Alvaro Guadamillas Herranz
- Title: Senior Software Engineer
- Role: The original developer of the application and an integral member of the team for knowledge transfer and consultation on the existing codebase.

Technical Management and Control: The project will follow the GitHub Flow, with version control, code review, and pull request-based development. This approach ensures collaboration, code quality, and progress tracking. The project will embrace agile principles, facilitating adaptability to changing requirements and encouraging regular communication between team members. The team will adhere to industry standards and best practices in software development, ensuring code quality, security, and maintainability. Unit and functional testing will be integral to the development process. A detailed project plan will be created, outlining the timeline, milestones, and cost estimates. Regular reviews will be conducted to ensure adherence to these parameters.

# 3.0 Assumptions, Constraints, Schedule and Design 
## 3.1 Assumptions  
The success of the IE Bank Account Management System software upgrade is contingent upon several key assumptions that need to be met. These assumptions encompass various aspects, including technology, personnel, and resources. Should any of these assumptions change, the project requirements may also be affected. The following assumptions have been identified:

Availability of Required Hardware and Software Platform:
- Assumption: The hardware and software platforms necessary for the development, testing, and deployment of the upgraded software will remain accessible and compatible throughout the project's lifecycle.
- Rationale: Any unanticipated changes or disruptions in the availability of these platforms could impact the development process, potentially leading to delays or technical challenges.

Stability in Technological Developments:
- Assumption: The current technological stack and dependencies will remain relatively stable during the project's development. There will be no significant, disruptive changes in the technologies or tools used.
- Rationale: Unforeseen technological advancements or shifts in the industry may necessitate adjustments in the software to maintain compatibility, security, or performance, which can lead to changes in the requirements.

Availability of Skilled Personnel:
- Assumption: The team members, including student developers and the original developer, will remain available throughout the project timeline and will possess the required technical skills and expertise.
- Rationale: Any unexpected unavailability or attrition of team members can affect project progress, quality, and the ability to meet the established timelines.

Availability of Specific Equipment and Tools:
- Assumption: Specialized equipment or tools necessary for the development and testing processes will remain accessible and operational.
- Rationale: Any disruptions in the availability or functionality of specific equipment and tools could lead to delays or modifications in the project plan to accommodate alternative solutions.

Consistency in Regulatory and Compliance Requirements:
- Assumption: The legal and regulatory landscape applicable to the banking industry and software development will remain consistent, and there will be no unexpected changes that require adjustments to the application.
- Rationale: Modifications in compliance and regulatory requirements may necessitate changes to the software to ensure continued adherence to industry standards and legal obligations.

It is important to regularly monitor these assumptions throughout the project's lifecycle to mitigate potential risks and respond promptly to any changes that might affect the software requirements or project outcomes. Adapting to changes and managing assumptions effectively is essential to ensure the success of the IE Bank Account Management System software upgrade.

## 3.2 Constraints  
The IE Bank Account Management System software upgrade faces several high-level constraints that shape the design and development process. These constraints are essential considerations for the project and may influence the design and implementation of the software. The identified constraints include:

Standards Imposed on the Solution: The software must adhere to industry standards, including banking and security standards, to ensure compliance and data integrity.

Schedule: The project operates under a predefined timeline, and any delays in the development process may have implications on the release date.

Budget: As a student project the upgrade is subject to budgetary limitations, and cost control is essential throughout the development cycle.
Preferred Software Programming Language(s): The project is required to utilize Vue.js for the front end and Python for the backend, as these are the preferred languages for the bank.

Required Development Tools: Specific development tools and software (e.g., version control systems, integrated development environments) are mandated for consistency and efficiency.

Handling of Security Requirements: Stringent security and data protection requirements must be maintained, which may affect the software's design and functionality.

Potential Risks: Project risks, such as unexpected technical challenges, must be considered and addressed, which may lead to alterations in the project plan.

Policy and Regulation: The software must align with applicable laws and regulations in the banking and financial industry, and any changes in these requirements will necessitate corresponding changes in the software design.

## 3.3 Schedule  
Tasks: Schedule of Tasks for Developing Each Deliverable Item:
1. Requirements Analysis and Refinement:
Task: Review and refine project requirements.
Duration: September 10th to September 20th

2. Technical Debt Assessment and Refactoring:
Task: Evaluate existing code, identify technical debt, and perform necessary refactoring.
Duration: September 21st to September 30th

3. Homepage Design and Implementation:
Task: Develop the user-friendly homepage and its functionality.
Duration: October 1st to October 7th

4. Account Creation Feature Development:
Task: Implement the account creation feature, including extended attributes.
Duration: October 8th to October 15th

5. Unit and Functional Testing:
Task: Create and execute unit tests and functional tests for the backend API code.
Duration: September 26th to October 8th

6. Integration with IE Bank API:
Task: Ensure seamless integration with IE Bank's API.
Duration: October 10th to October 15th

7. Deployment of User Acceptance Testing (UAT) Environment:
Task: Set up the UAT environment to mimic the production environment.
Duration: October 11th to October 15th

## Milestones and Deliverables
Requirements Document Refinement Completed:
September 20th

Technical Debt Assessment and Refactoring Complete:
September 30th

Homepage and Account Creation Features Developed:
October 7th

Unit and Functional Testing Completed:
October 8th

Integration with IE Bank API Successfully Achieved:
October 14th

User Acceptance Testing (UAT) Environment Deployed:
October 14th

# 4.0 General System Description  
## 4.1 System Context  
Specify whether the software is totally self-contained or is a component of a larger  software package. Describe the functions of each component and identify the respective  interfaces  

The IE Corp Bank Management Application is not entirely self-contained; it functions as a part of a larger software ecosystem. The application comprises three primary components:

Back End (ie-bank-be): This component handles the server-side operations, including API functionalities, database management, and business logic. It interacts with the Front End and interfaces with the Infrastructure components through APIs.

Front End (ie-bank-fe): The front end provides the user interface and user experience for customers. It interfaces with the Back End using HTTP requests and presents information to users through a web browser.

Infrastructure (ie-bank-infra): The infrastructure component is responsible for deployment and cloud resources. It plays a pivotal role in ensuring the availability, scalability, and reliability of the application.

These components work together to provide a complete banking management system. Interfaces between the Back End and Front End, as well as between the application and the Infrastructure, are maintained through HTTP API calls.

## 4.2 System Environments and Modes  
Describe the environments the proposed system requires; such as: test, development,  production, etc. Modes could consist of recovery, standby, outage, debug, etc.  
The proposed system operates in multiple environments to facilitate various phases of development and usage. These include:

Development Environment: Where the application is designed, coded, and tested by developers.

User Acceptance Testing (UAT) Environment: Mimics the production environment for pre-release testing.

Production Environment: The live environment where customers access the application for their banking needs, is a possible future integration not primarily part of the update described here.
The system also operates in different modes, including normal operation, recovery, standby, debugging, and handling outages. Each mode serves a specific purpose in the software development and maintenance life cycle.

## 4.3 User Characteristics  
Describe those characteristics of the end users that have an effect on the specific  requirements of the software. Some items to consider include:  
• Input display and user interface  
• Operator control requirements  
• User Operations and Practices

The user characteristics, particularly the administrative users at IE Corp, play a crucial role in shaping the specific requirements of the software. Considerations include:

Input Display and User Interface: The software must provide an intuitive, straight forward and user-friendly interface for users responsible for managing bank accounts. It must be possible to navigate from the Home page to the Accounts page. At the Accounts page it must be possible to  display all accounts and their account balance as well as add a new account with name, currency, and country. 

Operator Control Requirements: Administrative users require control and privileges within the system to add or edit accounts. They must have the capability to perform account management tasks with precision.

User Operations and Practices: Administrative users at IE Corp are responsible for overseeing and making changes to the accounts within the system. Their operations and practices guide the software's design and functionality, ensuring efficient and secure account management. 

## 4.4 Operational Scenarios  
Operational scenarios for the IE Corp Bank Management Application are designed to provide a comprehensive understanding of how the system is utilized under different conditions. These scenarios leverage the structured application components to ensure smooth operation, recovery, maintenance, and debugging. The application is structured to handle the following operational scenarios:

Normal Operation: In this scenario, the application operates under typical, day-to-day conditions. Users use the front end to access the bank accounts and manage accounts efficiently. The system interfaces with the infrastructure component to provide uninterrupted and secure services.

Disaster Recovery: Should a catastrophic event occur, the disaster recovery scenario ensures that the system can be restored swiftly. The infrastructure component plays a critical role in data protection and recovery, reducing downtime and ensuring business continuity through the integration of app monitoring and insights with Microsoft Azure.

System Standby During Maintenance: During system maintenance and updates, the system may temporarily go into standby mode. This ensures that customer-facing operations continue seamlessly, and administrative tasks are temporarily paused to avoid disruptions. The infrastructure component plays a key role in facilitating system updates and maintenance without impacting the end-user experience.

Debugging Sessions: Debugging scenarios allow developers to troubleshoot and identify issues within the application. These sessions occur in development and test environments, ensuring that code quality is maintained. The front end and back end components provide developers with the tools and interfaces needed to diagnose and rectify software issues.

## 4.5 Standards, Procedures, and Processes Used in this Project  
The IE Corp Bank Management Application adheres to established standards, procedures, and processes that are integral to the successful development and management of the software:

Documentation Procedures: The project employs comprehensive documentation practices to capture and maintain project details, requirements, and design throughout the software development lifecycle. This documentation is essential for ensuring transparency, traceability, and knowledge transfer.

Software Coding Standards: A well-defined set of coding standards and practices is followed during the software development process. These standards are maintained to ensure code consistency and quality across the application. The structured back-end (ie-bank-be) and front-end (ie-bank-fe) components are designed to accommodate these coding standards.

Reports and Review Standards: The project integrates regular review and audit standards as part of its development process. Reviews occur at various stages, and audits are performed to evaluate compliance with established criteria. These processes guarantee that code, documentation, and configurations meet the specified standards and project objectives. The application structure, including the test components and infrastructure (ie-bank-infra), supports these review and audit standards.

# 5.0 Functional Requirements

## 5.1 Engineering Algorithms and Business Rules:
FR-01: The system must implement algorithms and business rules for account management, including account creation, modification, and deletion. Business rules define user roles and permissions in general terms, such as administrator rights to edit accounts and have been implemented with branch protection rules and access to Azure resource settings.

## 5.2 Sources of Inputs and Validation:
FR-02: Inputs for account management can come from manual data entry by administrative users through the frontend of the app. Input data must undergo validation checks for accuracy, format, and data integrity.

## 5.3 Range of Validity of Input and Validation:
FR-03: The system must ensure that account data input falls within valid ranges, adheres to data types, and complies with banking standards and regulations. Validity checks are applied to prevent incorrect or inconsistent data from being processed.

## 5.4 Processing Requirements:
FR-04: Validity checks must be implemented to ensure that account management operations are accurate, complete, and secure. Sequence of operations should include user authentication, data retrieval, data modification, and transaction processing through the back end routes.

FR-05: The system must incorporate robust error handling mechanisms to address abnormal situations. When an error occurs during account management, informative error messages must be generated to guide users and administrators.

FR-06: In cases of degraded operations, the system should provide a limited but functional set of features to ensure continuity. For example, in case of a database failure, the system should allow viewing account data even if account modifications are temporarily disabled.
## 5.5 Outputs Required:
FR-07: The system must generate reports in common formats, such as PDF and CSV, to provide administrators with transaction summaries, account changes, and audit logs. These reports are accessible through the back end's routes.

FR-08: The system must provide an interface for administrators to view detailed transaction history and account information. This data is obtained from the database models stored in the back end.

## 5.6 Requirements Traceability Matrix (RTM):
A Requirements Traceability Matrix (RTM) will be maintained to track the requirements and features of the software throughout the software development process. Each requirement is uniquely numbered for traceability, making it easier to monitor the status and implementation of each requirement in the context of the application's components and structure.

| Requirement ID | Requirement Description | Implementation Status |
|---------------|--------------------------|-----------------------|
| REQ-001       | Users can access the home page. | Implemented |
| REQ-002       | Users can navigate to the accounts page. | Implemented |
| REQ-003       | Users can view a list of user accounts. | Implemented |
| REQ-004       | Users can add user accounts with the necessary fields. | Implemented |
| REQ-005       | Account information is stored in the backend. | Implemented |
| REQ-006       | User account information is stored securely. | Implemented |
| REQ-007       | Application is responsive and user-friendly. | Implemented |
| REQ-008       | Users can delete user accounts. | Implemented |
| REQ-009       | Users can edit user accounts. | Implemented |


# 6.0 Interface Requirements 

## 6.1 Major Interfaces between System and Users: 

User Interface (UI): The primary interface between the system and end-users. It encompasses the front-end component (ie-bank-fe), where customers interact with their bank accounts, and the back-end component (ie-bank-be), where administrators manage accounts.

## 6.2 Descriptions of Interfaces to External Components:

IE Bank API (External API): The application interacts with an external component, the IE Bank API, which serves as an interface to core banking functionalities. This API allows the application to access critical banking services and data securely.

Database Interface (PostgreSQL): The back-end component interfaces with the PostgreSQL database to store and retrieve account-related data. This interaction includes data retrieval, modification, and storage processes.
 
# 7.0 Data Management 

## 7.1 Data Sources and Repositories: 
The IE Corp Bank Management Application relies on specific data sources and repositories to function effectively.

Data Sources:
User Inputs: Data is sourced primarily from user inputs through the frontend. These inputs include account information, transactions, and settings.

IE Bank API: The external IE Bank API serves as a vital data source, providing real-time account and transaction data for display and management.

Data Repositories:
PostgreSQL Database (ie-bank-be.db): The application's primary data repository, where customer and account data is stored. The database tables house information such as account details, transaction logs, and user profiles.

## 7.2 Data Retention, Archival, and Warehousing: 

Data Retention: The system must retain transaction data for a specified duration, typically as required by regulatory authorities. This data retention policy ensures that historical transactions and account information are accessible when needed.

Data Archival: Archival processes are in place to move historical data to secondary storage for long-term preservation. Archiving ensures that historical data remains accessible for auditing and reporting.

Data Warehousing: While not explicitly mentioned in the structure, the application may include data warehousing capabilities for storing and aggregating historical data, which can be used for analytics, business intelligence, and reporting purposes. 

# 8.0 Non-Functional / Operational Requirements  

## 8.1 Security, Availability, Reliability, Recoverability and Business Continuity Describe the attributes of each of the topics listed  
• Security - describe the requirements for application system security controls; such  as authentication and authorization 
• Availability - System availability is the time when the application must be  available for use and times that are most acceptable for maintenance. 
• Reliability - Reliability is the probability that the system will be able to process  work correctly and completely without being aborted.  
• Recoverability - Recoverability is the ability to restore function and data in the  event of a failure and amount of time to restore functions after failure. 
• Business Continuity - Business continuity requirements capture the features and  actions pertaining to resumption of normal service, critical functions and  protection of data in the event of a catastrophic event.  

## 8.1.1 Security

At this stage the application is designed to perform the primary functions with loose security requirements. In future upgrades could include meet stringent security requirements such as:

Authentication: Users must be securely authenticated before accessing their accounts. This involves verifying user credentials, such as usernames and passwords.

Authorization: Role-based access control ensures that only authorized users can perform specific actions and access certain data.

Data Encryption: Sensitive data, including passwords and transaction data, must be encrypted both in transit and at rest to protect against unauthorized access.

## 8.1.2 Availability

Primary Availability: The application should be available for IE Corp users during normal business hours and extended hours for core services.

Scheduled Maintenance: Maintenance windows are established during off-peak hours to minimize customer disruption. Routine maintenance and updates should be transparent to users.

Recovery Time Objective (RTO): In the event of an outage, the application should aim to recover and be operational within a defined timeframe, minimizing downtime.

## 8.1.3 Reliability

Processing Reliability: The system is expected to process transactions and operations correctly and completely without unexpected failures or crashes.

Fault Tolerance: The application must be able to handle common faults gracefully, such as network issues, without impacting the user experience.

## 8.1.4 Recoverability

Data Restoration: Data must be restorable in case of data corruption or loss.

System Restoration: The application should be capable of restoring normal functions in the event of a system failure.

Recovery Time: In the event of a system failure, recovery processes should aim to restore full functionality within a defined time period.

## 8.1.5 Business Continuity
- Resumption of Normal Service: The system should be able to resume normal operations as quickly as possible.
- Critical Functionality: Critical functions, such as access to essential account data, must be prioritized and available during recovery.
- Data Protection: Measures should be in place to protect customer and transaction data during catastrophic events, ensuring data integrity.

## 8.2 Maintenance and Support 

Maintenance and support requirements are integral to the application's ongoing operation and development. These include:

- Regular Updates: The application should receive regular updates to fix bugs, enhance security, and add new features.
- Technical Support: Users and administrators should have access to technical support to address issues and inquiries.
- Documentation: Comprehensive documentation is essential for maintaining the application and providing users with guidance.

## 8.3 Performance, Capacity and Scalability 

• Describe the Static and Dynamic numerical requirements (i.e. number of  simultaneous users, size of tables, number of task/transactions to be completed  per unit time). 
• List the required capacities and expected volumes of major business transactions.  Estimate for at least 3-5 years. Expected volumes and capacities should be stated  in terms of current and future growth in business transactions. This input is used  to estimate the application's ability to either handle growing amounts of work or  to be readily enlarged (scalability).  

## 8.3.1 Static and Dynamic Numerical Requirements

Number of Simultaneous Users: The system should support simultaneous users without degrading performance.

Size of Tables: The database should efficiently manage tables with a specific tasks or transactions per unit of time without performance degradation.

## 8.3.2 Capacity and Scalability

Capacity Requirements: The system should meet expected volumes and capacities of major business transactions for at least 3-5 years. These volumes should account for current and anticipated growth in business transactions.

Scalability: The application's architecture should allow for easy expansion to accommodate growing workloads, ensuring the ability to handle increased transaction volumes in the future.

## 8.4 Technical Reviews, Audits, and Walk-Through: Regular technical reviews and audits are scheduled as part of the application's development and maintenance:

Review Meetings: Review meetings occur at defined intervals during the development and maintenance phases.

Description of Reviews: Reviews encompass code quality, security assessments, and compliance with standards.

Pass/Fail Criteria: Each review or audit has specific pass/fail criteria to ensure that the application meets defined quality, security, and compliance standards.

Number of Task/Transactions: The application should handle a certain number of records. 

## 8.4 Technical Reviews, Audits, and Walk-Through 

In line with the schedule of milestones and deliverables for the IE Corp Bank Management Application, a series of technical reviews, audits, and walk-throughs have been planned to ensure that the software meets quality, security, and compliance standards.

## 8.4.1 Schedule for Review Meetings:

### Requirements Document Refinement Review:
- Schedule: Review to be conducted on September 20th.
Description: This review focuses on the refinement and completeness of the requirements document, ensuring that all functional and non-functional requirements are well-documented and align with project goals.
- Pass/Fail Criteria: The requirements document should be comprehensive, accurate, and aligned with project objectives. Any missing or ambiguous requirements should be addressed.

### Technical Debt Assessment and Refactoring Review:
- Schedule: Review to be conducted on September 30th.
- Description: This review centers on assessing and addressing technical debt in the application's codebase. It aims to identify and mitigate code quality issues and inefficiencies.
- Pass/Fail Criteria: The review should lead to the identification and planned resolution of technical debt items. Code quality and performance improvements should be evident.

Homepage and Account Creation Features Development Review:
- Schedule: Review to be conducted on October 7th.
- Description: This review examines the development of the homepage and account creation features within the front-end component. It assesses adherence to design specifications and functionality.
- Pass/Fail Criteria: The homepage and account creation features should be developed as per specifications, without major functionality gaps or issues.

# 9.0 Software Modeling

## 9.1 Use Case and Sequential Model

| Use Case ID | Use Case Description |
|-------------|-----------------------|
| UC-001      | **Add Bank Account**<br>
  - User can add a new bank account.
  - Inputs: Currency, Name, Country.
  - Outputs: Confirmation message.

| UC-002      | **Delete Bank Account**<br>
  - User can delete an existing bank account.
  - Inputs: Select the account to delete.
  - Outputs: Confirmation message.

| UC-003      | **Edit Bank Account**<br>
  - User can edit an existing bank account's details.
  - Inputs: Select the account to edit, modify Currency, Name, or Country.
  - Outputs: Confirmation message.

| UC-004      | **View Bank Account Details**<br>
  - User can view details of a bank account.
  - Inputs: Select the account to view.
  - Outputs: Display Currency, Name, Country.

## 9.2 Class Model

### Class Diagram
<img width="857" alt="Screenshot 2023-10-14 at 14 55 17" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/83d1be2b-d070-4cde-af62-a9429f93e1e5">

<img width="658" alt="Screenshot 2023-10-14 at 14 55 30" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/00068185-2847-46ee-bd74-a5c2b4978888">


# 10.0 SQA Requirements 
SQA Requirements vary based on Software Type and target TRL. Before completing this  section, the author should review the requirements.

In the context of the IE Corp Bank Management Application, Software Quality Assurance (SQA) requirements play a vital role in ensuring the quality and reliability of the software. GitHub workflows and Azure are integral parts of the development and quality assurance process.

## 10.1 Quality Plan 

Change Control: Change control procedures are essential for managing changes to the project scope effectively. In the context of the application, GitHub workflows are leveraged for change control. The process includes:

Branch-based Workflow Strategy: Changes are proposed through branches in the version control system. Pull requests are used for peer review, and approvals are granted through this process.

GitHub Workflows: Automated workflows within GitHub are utilized to ensure that changes are reviewed, approved, and tested before they are merged into the main codebase. This involves automated testing, code reviews, and the approval of designated stakeholders.

Configuration Management: To manage multiple development builds and avoid confusion, the application uses GitHub and Azure. Configuration management procedures include:

GitHub Repository: The application's codebase is stored in a GitHub repository, ensuring that all development builds are tracked and versioned.

Continuous Integration (CI): GitHub workflows are configured for continuous integration, which automatically builds and tests the software whenever changes are made. Azure pipelines may be integrated for additional build and test capabilities.

Release Control: Release control defines criteria for releasing the software, including verification and validation. In the context of the application, the following processes are used:

GitHub Releases: GitHub's release feature is used to package and release software versions. Each release is subject to verification and validation to ensure it meets quality and functionality requirements.

Azure Testing: Azure Application Insights is utilized to monitor and verify the performance and functionality of the application. This includes monitoring for availability, response times, and error rates.

Testing Description: Testing is a critical part of the quality plan for the IE Corp Bank Management Application. Testing procedures, objectives, and responsibilities are well-defined. Key elements include:

Incremental Testing: Testing is executed incrementally during development, focusing on modules, unit testing, and integration testing. GitHub workflows are used to trigger automated tests with each code change.

GitHub Actions: GitHub actions are configured to automate testing processes. Unit tests and functional tests for the back-end API code are run automatically upon code changes. Azure Application Insights may also monitor the application's performance and functionality during testing.

User Acceptance Testing (UAT): The deployment of a UAT environment allows for the testing of the entire application in a production-like environment. This environment, configured using Azure, mimics the production system to ensure that the application meets user expectations.

Defect Tracking: Defect tracking is a crucial component of SQA to ensure the software's quality. GitHub and Azure are used for defect tracking:

GitHub Issues: GitHub's issue tracking system is used for logging and tracking software defects. Issues are logged, assigned, tracked, and resolved through the platform.

Azure Application Insights: Azure Application Insights may capture telemetry data to identify and address runtime errors and issues, ensuring that the software operates reliably in the production environment.

These SQA requirements, supported by GitHub workflows and Azure tools, enable the IE Corp Bank Management Application to maintain high-quality software throughout its development, testing, and deployment phases. The combined use of version control, automated testing, and continuous monitoring ensures a robust and reliable software product.

## 10.2 Test Plan  

• Testing Approach: The testing approach for the entire system involves a comprehensive evaluation of the software. This includes testing various features and components. Major testing activities include unit testing, functional testing and user acceptance testing. Testing tools like pytest and coverage analysis will be utilized.

• Testing Tasks to be Performed: The testing tasks include test case design, test execution, defect reporting, and test data management. Responsible individuals include the development team defined above.

## 10.3 Testing Schedule:  
The testing schedule for the IE Corp Bank Management Application includes the following tasks and major milestones:

Start of Module Testing: Scheduled for September 25, 2023
End of Module Testing: Targeted for September 28, 2023
System Build Initiation: Planned for September 31, 2023
Test Script Creation: Set to begin on October 1, 2023
Deploying UAT Testing: Commencing on October 5, 2023

These milestone dates are seamlessly integrated into the master project schedule to ensure efficient management of the testing phase. 

## 10.4 Documentation Plan
For the Bank Account Management App, the planned documentation is as follows, with reference to the System Requirement Report (SRD) for updates, and the rest for future implementations:

- User Manual (Updated)
- Installation Instructions (Updated)
- Solved Example Problems (Updated)
- Online Help (Future Implementation)
- Detailed User Assistance
- FAQs and Troubleshooting
- Programmer's Manual (Future Implementation)
- Code Documentation
- Developer Guidelines
- Administrator's Manual (Future Implementation)
- System Maintenance Procedures
- User Management
- Specifications Document (Future Implementation)
- Detailed System Requirements
- Functional and Non-functional Requirements
- Design Documents (Future Implementation)
- Architectural Overview
- User Interface Design

## 10.5 Delivery, Installation, and Acceptance 
In the context of the IE Corp Bank Management Application, the delivery and acceptance of the software product will follow these guidelines:

Installation: The planned method for installation will be a collaborative effort. Users will have the option to install the software independently using provided installation instructions. Alternatively, customer company internal IT services can assist in the installation process. In some cases, external contractors may be employed for installation. The installation process will consider data transfer from prior releases, ensuring a smooth transition for existing users. Compatibility with software elements from prior releases will be maintained.

Usability: The software will prioritize user-friendliness. The user interface will be designed with a focus on ease of use and efficiency. User feedback and testing will be essential in fine-tuning usability aspects.

Acceptance: The acceptance criteria for deploying the system into the production environment will be defined in the Software Requirement Document (SRD). Stakeholders and specific end-users will participate in testing to ensure that the software meets the specified functional and non-functional requirements. Once the defined acceptance criteria are met, the software will be considered ready for full operation. 

# 11.0 Appendices  
<img width="865" alt="Screenshot 2023-10-15 at 15 52 44" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/c9f011f4-84d6-4341-aa22-041e23535854">



