
# 1. Introduction

## Product Description

- *Purpose:*
  - Describe why the software (or upgrade) is being developed.
  - List the most important features and capabilities.
  - Specify the objectives the software project intends to accomplish.

- *Decision Summary:*
  - Summarize the decision to develop software of a particular type.

# 2. Constraints

- *Limiting Factors:*
  - Standards (including hardware and software) Imposed on the Solution.
  - Schedule.
  - Budget.
  - Preferred Software Programming Language(s).
  - Required Development Tools.
  - Handling of Security Requirements (if any).
  - Potential Risks.
  - Policy and Regulation.

# 3. General System Description

## System Context

- Specify whether the software is self-contained or a component of a larger package.
- Describe functions of each component and identify respective interfaces.

## System Environments and Modes

- Describe required system environments (e.g., test, development, production).
- Specify operational modes (e.g., recovery, standby, outage, debug).

## User Characteristics

- Characteristics affecting software requirements:
  - Input display and user interface.
  - Operator control requirements.
  - User Operations and Practices.

## Operational Scenarios

- Provide descriptive examples of system usage in various scenarios.
  
## Standards, Procedures, and Processes

- Include documentation procedures, software coding standards, reports, and review standards.

# 4. Functional Requirements

- High-level business functions performed by the system.
  - Engineering algorithms and business rules.
  - Sources of inputs (manual data entry, read files, etc.).
  - Range of input validity and validation.
  - Processing requirements.
  - Outputs required.
  - Requirements Traceability Matrix (RTM).

# 5. Interface Requirements

- Specify major interfaces between system and users.
- Describe each interface with external hardware devices or other application systems.

# 6. Non-Functional / Operational Requirements

- Describe non-functional requirements.
  
## Maintenance and Support

- Describe maintenance and support requirements.

# 7. Software Modeling

## Use Case and Sequential Model

- Add Use Case and Sequence diagram/s.
  
*Summary:*
  
- For personalized or restricted information, a new user must register a username and password.
  
*Basic Flow:*

1. User indicates a desire to register.
2. System requests a username and password.
3. User enters a username and password.
4. System checks for duplicate usernames.
5. System requests additional information.
6. User enters information.
7. System determines user's location and access level, stores information.
8. System executes use case Register Preferences.
9. System starts a login session and displays a welcome message.

*Alternative Flows:*

- If the username duplicates an existing one, go back to step 2.
- If a required field is not entered, display a message and repeat step 4.

*Extension Points:*

- Register Preferences

*Preconditions:* 

- None

*Postconditions:*

- User can now obtain data and perform functions according to their registered access level.

*Business Rules:*

- Registered user's location is the SBE location nearest their zip code.
- Access levels:
  - 0: User can access only data classification 0.
  - 1: User can access data classification <= 1.
  - 2: User can access data classification <= 2.
  - Default access level is 0.

## Class Model

- Add Class diagram/s depicting the software.

# 8. SQA Requirements

## Test Plan

- *Description:*
  - Reference developer's approach to testing documented in the Quality Plan.
  - Describe processes to be used.

- *Testing Approach:*
  - Overview of the plan for testing the entire system.
  - Major testing activities, techniques, and testing tools.

- *Testing Tasks to be Performed:*
  - List of tasks enabling resource and time decisions.
  - Includes responsible individuals or organizations.
