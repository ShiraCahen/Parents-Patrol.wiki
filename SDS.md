## Introduction Document Goals:
This document will describe in detail the software architecture and design of our project. 
In this document we will describe the structure of the various classes in our project.
This document will provide several views of the system design to facilitate communication and understanding the system. 
We intend to capture the significant architectural and design decisions in our project.

## Main Goals:
1. Planning the system correctly and efficiently.
2. Preparing a clear code without duplicates divided into organized structures. 
3. Checking the correctness of the software design.
4. Preparing an orderly structure as a preparetion to write the code.
5. Checking the correctness of the structure.

## Main Capabilities:
Capability | Description| Risk level |
--- | --- | ---|
Registering into the system|Our group members need to be able to register into the system|high| 
Adding an event in real time|Every volunteer can add a real-time event and send it to the admin and to the coordinator.|high|
Generate reports and send them in real time|The volunteer will fill report in real time and it will be send to the staff.|high|
Adding a new volunteer and coordinator|The admin can add coordonators into the system. the coordinators can add volunteers into the system.|high|
Statistic report and sum paragraph|The system will provide statistics with different criteria. Moreover the system will provide a sum paragraph about a hot area to the admin|medium|
Verifying that the user is real|Check in the database that the logged in user is indeed an existing user|medium|
Ussing app|The volunteer can login and fill in events: in real time or after the patrol|high|

## Related Documentation:
[risk management][risk]

[risk]:https://github.com/ShiraCahen/Parents-Patrol/wiki/Risk-Managment

## UML Modeling:
Deployment Diagrams
deployment diagrams

## Class Diagrams:
class diagram

## Statechart Digram:

<img src = "https://github.com/ShiraCahen/Parents-Patrol/blob/master/pic/StatechartSDS.jpg"/>

Persistence
Still the organization has not decided where to store database. Currently the application's data, the information about the activities, as well the system structure and objects - will be stored in a database placed at the organization’s server firebases.
When the device regains connection, the real-time Database synchronizes the local data changes with the remote updates.
Additional maintenance and management will be in the hands at Anti Drug & Alcohol Jerusalem.
Non-functional Requirements
The design suggested in this document is related to the following non-functional requirements:

security - The system protects the details of patients in the organization by not being accessible to any user or available to the public, but only to the organization's managers who need this information.
maintainability - The customer is given the ability to change the product according to his requirements, meaning that the customer will be able to continue to repair and modify the finished application easily without us. We provide this option because the application provides the customer with things that can be changed such as: route changes (different tour routes can change due to changes in levels of activities in certain places), change of team leaders (departure or change of staff), and so on..
usability - The product will contribute to the efficiency of the organization's work: through a more convenient and accessible information gathering, access to the tour map in real time. When these are the main problems that are currently being created for the customer.
Initial Test Plan (optional)
In order to make sure that our program will create genuine reports and will show the correct and realistic statistics, there is a need in tests that will verify this issue.

Accessing from different Mobile Phones .
Opening dummy accounts and check the behavior the application.
After insert a new volunteers to the BD there is a need to verify that all data was fully and correctly uploaded.
After Add and remove volunteers from the trainer lists.
Creating a genuine report that reflects the correct information.
Check the availability of push notifications by sending event and attendance form submit.
Build prototype sketch and present it to the client
Testing the application with the client framework
Test the database by trying to save a lot of information and see how we maintain it effectively.