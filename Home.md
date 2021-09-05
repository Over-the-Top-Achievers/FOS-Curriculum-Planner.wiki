# Curriculum planner for Faculty of Science

**Problem**: Design a system that allows students to pick and plan their undergraduate degree. Students should be able to select courses at 1st, 2nd and 3rd year levels, and the system will inform them if there is a clash, if they are short of points, if they are missing a co-requisite or prerequisite and provide suggestions as to what courses they should pick so that they graduate in minimum time.

**Solution**: Proposed solution is a curriculum planning website which is an organizational tool that will create a full curriculum. A student will be able to create a curriculum from a list of courses and be informed about the credit, diagonal slot, prerequisites, corequisites, additional courses they can take and verify of there are any conflicts or problems. 

Software Architecture: Three tier MVC (model, view, control) architecture.

## Website functions:

Login Functionality
Course list display functionality
Students should be able to add, remove, search for and verify combinations of courses
Admin should be able to add and remove courses from the site; edit information about courses like credits, diagonal slot etc.

## Benefits of purposed system:

Current system does not display prerequisites, corequisites of systems. It also displays every course available at your current level of study without taking into your completed courses or other selected courses. It does not give you an understanding of what courses pair well and alternatives to clashes between selected courses. We intend for the new system to be more intuitive and provide the above missing information in order to minimise confusion and allow students to have a clearer understanding of their curriculums.

# Requirement analysis:

## Purpose and scope of system:

The application enables students to plan their curriculum for any undergraduate year in the science faculty. They will be able to add, remove and view possible combinations of courses in an intuitive and easy to understand way allowing them to easily plan their curriculum and graduate in the shortest number of years possible.

## Functional Requirements:

Login Functionality
Course list display functionality
Students should be able to add, remove, search for and verify combinations of courses
Admin should be able to add and remove courses from the site; edit information about courses like credits, diagonal slot etc.

## Non-Functional Requirements:

Performance
Scalability
Availability
Reliability
Maintainability
Security
Data Integrity
Usability

# High Level Architecture Descriptions:

## UML diagrams:

## Development View:

**Component diagram:** helps break complex systems down into smaller components making it easier to depict.

## Logical View:

**Communication diagram:** describes communication between collaborative objects. The core components are the messages exchanged between objects.

**Class diagram:** contain classes with their attributes (data fields) and their behaviours (member functions) and the relation between the different classes

## Physical View:

**Deployment diagram:** Used to visualise the relation between software and hardware. Physical model of how artefacts(software components) are deployed on nodes (hardware components)

## Process View:

**Activity diagram:** Describes the flow of different actions and activities, and the relationships behind them. It shows the objects used and created by said activities.

**Sequence diagram:** describes the sequence of messages and interactions that happen between actors and objects. Objects or actors can only be active when they are needed or another object wants to communicate with them.

## Scenarios:

**Use case diagram:** used to analyse high-level requirements are expressed through different uses cases.