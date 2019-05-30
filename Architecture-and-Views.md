# 1. Architectural Representation

This document presents the architecture as a series of views; use case view, logical view, process view, deployment view and implementation view. These are views on an underlying Unified Modeling Language (UML) model. This document also describes the data view, performance and quality views of the system.

## 1.1 Logical View
Audience: Designers, Programmers, Testers
Area: Functional requirements - system layers describes the design of object model

## 1.2 Process View
Audience: Programmers
Area: Non-functional requirements - describes the design’s concurrency and synchronization aspects.

## 1.3 Development View
Audience: Programmers, Testers
Area: Software components - describes the modules and subsystem divisions of the system.

## 1.4 Physical View
Audience: Database administrators, system engineers, deployment managers
Area: Persistence - describes architecturally significant persistent elements in the data model. Describes the mapping of the software onto the hardware and shows the system’s distributed aspects.

# 2. Architectural Goals and Constraints

There are some key requirements and system constraints that have a significant bearing on the architecture. They are:

## 2.1 Server Side
(WDL) Web Data Labeling will be hosted on a web server. Since this is a web based application, the underlying client OS can be any computer operating system (Linux, MAC, Windows). Apache will be used as the central database server. All communication with client has to comply with public HHPS, TCP/IP communication protocol standards.

## 2.2 Client Side
Users will be able to access WDL only online. Initially, this will be hosted as a standalone application but may later be integrated with other systems. Clients/users are expected to use a modern web browser such as Mozilla Firefox 10, Internet Explorer 9, Google Chrome, or Safari to get full user experience.

## 2.3 Persistence
All the data will be saved in the central server. This is a relational database that implements the 3rd normal form (Apache).

## 2.4 Reliability/Availability
The system will be subjected to several continuous testing (unit testing, integration testing, system testing) before being deployed to make sure that the system is reliable. These tests will be implemented at every phase of development. The Apache server can respond to many clients at the same time while maintaining data integrity.

## 2.5 Performance
The system responds to any request under standard database and web server timeouts (30 seconds). The system performance also depends on available hardware, network and internet connection capabilities. Actual performance can only be determined after the system is deployed and tested.

## 2.6 Development Tools
The project incorporates many development tools :
 * Database : MySQL (phpmyadmin lamp server)
 * Schedule : taiga.io
 * Diagrams : draw.io
 * Coverage and CI : travis-ci.org

# 3. Diagrams Representing Views

## 3.1. Deployment Diagram

![Deployment Diagram](https://github.com/Rovholo/datalabel/blob/master/Deployment%20Diagram.png)

## 3.2. Component Diagram

![Component Diagram](https://github.com/Rovholo/datalabel/blob/master/componentdiagram(1).png)

## 3.3. Use Case Diagram

The use case diagram provides an overview of the set of use cases and the actors that interact with them. Our system has two actors: the administrator (Richard) and the user. The administrator is responsible for uploading images and managing labels. The user labels images uploaded by the administrator.
![Use Case Diagram](https://github.com/Rovholo/datalabel/blob/master/usecasediagram(1).png)

## 3.4. ERD

![Entity Relationship Diagram](https://github.com/Rovholo/datalabel/blob/master/SDProjectERD.png)

# 4. Size and Performance

The selected architecture supports the sizing and timing requirements through the implementation of a client-server architecture. The client portion is implemented on local campus PCs or remote dial up PCs. The size of the software is still not calculated but will be known by the end of the project. The client computers need to have a web browser to access the system. All the functionalities will be processed at the backend. The components have been designed to ensure that minimal disk and memory requirements are needed on the PC client portion.