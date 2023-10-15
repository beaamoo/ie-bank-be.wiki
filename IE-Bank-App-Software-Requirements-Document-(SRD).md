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
Performing Organizations and their Responsibilities:
Project Lead: Beatrice Mossberg
Title: Software Engineer
Role: Responsible for overseeing and developing the upgrade to the existing IE Bank Account Management Application.

Original Developer: Alvaro Guadamillas Herranz
Title: Senior Software Engineer
Role: The original developer of the application and an integral member of the team for knowledge transfer and consultation on the existing codebase.

Technical Management and Control: The project will follow the GitHub Flow, with version control, code review, and pull request-based development. This approach ensures collaboration, code quality, and progress tracking. The project will embrace agile principles, facilitating adaptability to changing requirements and encouraging regular communication between team members. The team will adhere to industry standards and best practices in software development, ensuring code quality, security, and maintainability. Unit and functional testing will be integral to the development process. A detailed project plan will be created, outlining the timeline, milestones, and cost estimates. Regular reviews will be conducted to ensure adherence to these parameters.

# 3.0 Assumptions, Constraints, Schedule and Design 
## 3.1 Assumptions  
The success of the IE Bank Account Management System software upgrade is contingent upon several key assumptions that need to be met. These assumptions encompass various aspects, including technology, personnel, and resources. Should any of these assumptions change, the project requirements may also be affected. The following assumptions have been identified:

Availability of Required Hardware and Software Platform:
Assumption: The hardware and software platforms necessary for the development, testing, and deployment of the upgraded software will remain accessible and compatible throughout the project's lifecycle.
Rationale: Any unanticipated changes or disruptions in the availability of these platforms could impact the development process, potentially leading to delays or technical challenges.
Stability in Technological Developments:
Assumption: The current technological stack and dependencies will remain relatively stable during the project's development. There will be no significant, disruptive changes in the technologies or tools used.
Rationale: Unforeseen technological advancements or shifts in the industry may necessitate adjustments in the software to maintain compatibility, security, or performance, which can lead to changes in the requirements.
Availability of Skilled Personnel:
Assumption: The team members, including student developers and the original developer, will remain available throughout the project timeline and will possess the required technical skills and expertise.
Rationale: Any unexpected unavailability or attrition of team members can affect project progress, quality, and the ability to meet the established timelines.
Availability of Specific Equipment and Tools:
Assumption: Specialized equipment or tools necessary for the development and testing processes will remain accessible and operational.
Rationale: Any disruptions in the availability or functionality of specific equipment and tools could lead to delays or modifications in the project plan to accommodate alternative solutions.
Consistency in Regulatory and Compliance Requirements:
Assumption: The legal and regulatory landscape applicable to the banking industry and software development will remain consistent, and there will be no unexpected changes that require adjustments to the application.
Rationale: Modifications in compliance and regulatory requirements may necessitate changes to the software to ensure continued adherence to industry standards and legal obligations.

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
Requirements Analysis and Refinement:
Task: Review and refine project requirements.
Duration: September 10th to September 20th
Technical Debt Assessment and Refactoring:
Task: Evaluate existing code, identify technical debt, and perform necessary refactoring.
Duration: September 21st to September 30th
Homepage Design and Implementation:
Task: Develop the user-friendly homepage and its functionality.
Duration: October 1st to October 7th
Account Creation Feature Development:
Task: Implement the account creation feature, including extended attributes.
Duration: October 8th to October 15th
Unit and Functional Testing:
Task: Create and execute unit tests and functional tests for the backend API code.
Duration: September 26th to October 8th
Integration with IE Bank API:
Task: Ensure seamless integration with IE Bank's API.
Duration: October 10th to October 15th
Deployment of User Acceptance Testing (UAT) Environment:
Task: Set up the UAT environment to mimic the production environment.
Duration: October 11th to October 15th

## Milestones and Deliverables
Requirements Document Refinement Completed:
Milestone Date: September 20th
Technical Debt Assessment and Refactoring Complete:
Milestone Date: September 30th
Homepage and Account Creation Features Developed:
Milestone Date: October 7th
Unit and Functional Testing Completed:
Milestone Date: October 8th
Integration with IE Bank API Successfully Achieved:
Milestone Date: October 14th
User Acceptance Testing (UAT) Environment Deployed:
Milestone Date: October 14th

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
These requirements should describe high-level business functions performed by the  system. Each requirement should be uniquely numbered and identified for traceability.  
• Describe engineering algorithms and business rules to be used in general terms  • Describe sources of inputs (manual data entry, read files, etc.) 
• Describe the range of validity of input and validation  
• Describe any processing requirements: such as validity checks, sequence of  operations, error handling, or responses to abnormal situations and degraded  operations  
• Describe the outputs required: such as report formats, plotting, etc. 
• Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM)  helps track the requirements and features of the software throughout the software  process. 

## 5.1 Engineering Algorithms and Business Rules:
FR-01: The system must implement algorithms and business rules for account management, including account creation, modification, and deletion. Business rules should define user roles and permissions in general terms, such as administrator rights to edit accounts.
## 5.2 Sources of Inputs and Validation:
FR-02: Inputs for account management can come from manual data entry by administrative users through the back end's routes. Input data must undergo validation checks for accuracy, format, and data integrity.
## 5.3 Range of Validity of Input and Validation:
FR-03: The system must ensure that account data input falls within valid ranges, adheres to data types, and complies with banking standards and regulations. Validity checks should be applied to prevent incorrect or inconsistent data from being processed.
## 5.4 Processing Requirements:
FR-04: Validity checks must be implemented to ensure that account management operations are accurate, complete, and secure. Sequence of operations should include user authentication, data retrieval, data modification, and transaction processing through the back end routes.
FR-05: The system must incorporate robust error handling mechanisms to address abnormal situations. When an error occurs during account management, informative error messages must be generated to guide users and administrators.
FR-06: In cases of degraded operations, the system should provide a limited but functional set of features to ensure continuity. For example, in case of a database failure, the system should allow viewing account data even if account modifications are temporarily disabled.
## 5.5 Outputs Required:
FR-07: The system must generate reports in common formats, such as PDF and CSV, to provide administrators with transaction summaries, account changes, and audit logs. These reports are accessible through the back end's routes.
FR-08: The system must provide an interface for administrators to view detailed transaction history and account information. This data is obtained from the database models stored in the back end.
## 5.6 Requirements Traceability Matrix (RTM):
A Requirements Traceability Matrix (RTM) will be maintained to track the requirements and features of the software throughout the software development process. Each requirement is uniquely numbered for traceability, making it easier to monitor the status and implementation of each requirement in the context of the application's components and structure.

<img width="865" alt="Screenshot 2023-10-15 at 15 52 44" src="https://github.com/beaamoo/ie-bank-be/assets/118908954/c9f011f4-84d6-4341-aa22-041e23535854">

