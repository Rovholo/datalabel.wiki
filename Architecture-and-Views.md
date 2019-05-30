Architecture and Views

1. Architectural Representation

This document presents the architecture as a series of views; use case view, logical view, process view, deployment view and implementation view. These are views on an underlying Unified Modeling Language (UML) model. This document also describes the data view, performance and quality views of the system.

1.1 Logical View

Audience: Designers, Programmers, Testing staff Area: Functional requirements, system layers Describes the design of object model

1.2 Process View

Audience: Programmers Area: Non-functional requirements, describes the design’s concurrency and synchronization aspects.

1.3 Development View

Audience: Programmers, code testers Area: software components, describes the modules and subsystem divisions of the system.

1.4 Physical View

Audience: DB administrators, system engineers, deployment managers Area: Persistence- describes architecturally significant persistent elements in the data model. Describes the mapping of the software onto the hardware and shows the system’s distributed aspects.

2. Architectural Goals and Constraints

There are some key requirements and system constraints that have a significant bearing on the architecture. They are:

2.1 Server side

ESS (Exam Scheduling System) will be hosted on a web server. Since this is a web based application, the underlying client OS can be any computer operating system (Linux, MAC, Windows). Apache will be used as the central database server. All communication with client has to comply with public HHPS, TCP/IP communication protocol standards.

2.2 Client side

Users will be able to access ESS only online. Initially, this will be hosted as a standalone application but may later be integrated with other university systems.Clients/users are expected to use a modern web browser such as Mozilla Firefox 10, Internet Explorer 9, Google Chrome, or Safari to get full user experience.

2.3 Persistence

All the data will be saved in the central server. This is a relational database that implements the 3rd normal form (Apache).

2.4 Reliability/Availability

The system will be subjected to several continuous testing (unit testing, integration testing, system testing) before being deployed to make sure that the system is reliable. These tests will be implemented at every phase of development. The Apache server can respond to many clients at the same time while maintaining data integrity.

2.5 Performance

The system responds to any request under standard database and web server timeouts (30 seconds). The system performance also depends on available hardware, network and internet connection capabilities. Tasks like the timetable generation on hundreds of courses may take comparatively high time. Therefore, actual performance can only be determined after the system is deployed and tested.

2.6 Development tools

The project incorporates many development tools :
