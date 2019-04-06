# 1. Architectural Representation

This document presents the architecture as a series of views; use case view, logical view, process view, deployment view and implementation view. These views underlie the Unified Modeling Language model. This document also describes the data view, performance and quality views of the system.

## 1.1 Logical View 
Audience: Designers, Programmers, Testing staff
Area: Functional requirements & System layers, describes the design of object model

## 1.2 Process View 
Audience: Programmers
Area: Non-functional requirements, describes the concurrency and synchronization of the design.

## 1.3 Development View
Audience: Programmers, Code Testers
Area: Software components, describes the modules system. 

## 1.4 Physical View
Audience: DB administrators, system engineers, deployment managers
Area: Persistence, describes architecturally significant persistent elements in the data model. Describes the mapping of the application onto the hardware and shows the system’s distributed feature.

# 2. Architectural Goals and Constraints
We highlight a few some notable requirements and constraints

## 2.1 Server Side
Tutor-Tracker is a mainly a mobile application, a web application may also be developed if time allows. The underlying client Operating System is Android. If a web application is developed, it is envisaged that it would work on any OS(Linux, MAC and Windows). The lamp server will be used as the database server, this will need internet connection via HTTPS.

## 2.2 Client Side
Users will access the application on their Android handsets. The handsets' Android version must be 5.1(Lollipop_MR1) and above

## 2.3 Persistence
All the data will be saved in the central server. This is a relational database that implements the 3rd normal form (MySQL on LAMP) and ensures a very good level of data integrity.

## 2.4 Reliability/Availability
The system will be subjected to several continuous testing (unit testing, integration testing, system testing) before being deployed to make sure that the system is reliable. These tests will be implemented at every sprint of development.

## 2.5 Performance
The application responds to any request under standard database and web server timeouts (30 seconds). The system performance depends on the mobile handset, network and internet connection capabilities. Other tasks like generating and scanning many QR codes in a short space of time may take _more_ time. 

## 2.6 Development Tools
The project incorporates many development tools.
* Programming: [Java](https://www.java.com/en/)
* Testing: [Codecov](https://codecov.io/)
* Continuous Integration: [Travis CI](https://travis-ci.org/)
* Database: [MySQL](https://www.mysql.com/)
* Diagrams: [Draw](https://www.draw.io/)
* Schedule: [Taiga](https://taiga.io/)
* Version Control: [Github](https://github.com/)

# 3. Architecturally Significant Use Cases
Use Case Diagram:

# 4. Logical (Class) View 

This is a description of the logical view of the architecture. It describes the most important classes, their organization in service packages and subsystems, and the organization of these subsystems into layers. It also describes the most important use-case realizations, for example, the dynamic aspects of the architecture. A class diagram is included to illustrate the relationships between architecturally significant classes, subsystems, packages and layers.

## 4.1 Layering

The Tutor-Tracker application is divided into 3 layers. The layering model used is based on associating each layer with a particular responsibility. This model was chosen because it separates various responsibilities from one another to improve app development, re-usability and maintenance. [[https://github.com/KhanyileBN/dummy-repo/blob/master/3%20Tier%20Layers.png|center|100px|3-Tier]]

## 4.2 Architecturally Significant Design Packages

Class Diagram:

# 5. Process View
A description of the process view of the architecture. 