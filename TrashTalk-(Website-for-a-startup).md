# TrashTalk Background:

TrashTalk is a BYU startup aimed at making waste and recycling collection more efficient and more sustainable using Internet of Things technology. We create sensors that monitor the fullness of containers and dumpsters and use that data to provide collection optimization reducing unnecessary pickups and routes and thereby reducing collection costs.

Currently, the sensors report data via a cloud service called Particle.io. Particle has API’s but typically we’ve used webhooks to send the sensor data when they report, in JSON format.
We need a website that is well built and can scale up to help customers use this data.

## Requirements

### Version 0:

#### Front-End
* Secure Log-in screen
* Map view of containers
* List view of containers and current status
* **All pages must be mobile friendly**

#### Back-End
* Persistent Users
* Authentication endpoint
* Container endpoint
* Migrate current sensor data from firebase to Amazon RDS

### Version 0.1:

#### Front-End
* Editable list of containers
* Ability to add/remove containser to/from routes

#### Back-End
* Route endpoint
* API for sensors to report data to Amazon RDS

### Version 1.0:

#### Front-End
* Editable list of sensors
* Editable list of users for admin-role users
* Editable list of routes
* User settings page
* Alerts for disfunctional Sensors

#### Back-End
* Settings endpoint
* Sensor endpoint
* User endpoint
* Role-based resource access control
* Automated Alerts

***

## Status reports:

1. [Status Report 1](https://drive.google.com/open?id=1tVyKj06c-P-MPFqZxn4qVR6YupNmVYG3seu5ipISqPY)
2. [Status Report 2](https://docs.google.com/spreadsheets/d/1WGfN7mOBMsOuHEmAKyczFufJiyBvZvWx4PuaJuA6c3A/edit?usp=sharing)

## Org Chart:

![Org Chart](http://mikeliddle.com/assets/OrgChart.png)

**Project Manager:**
Plan and organize the workflow for the project.  Work hard to ensure that obstacles are removed and that team members are able to accomplish the tasks they are given.  Interact with the company to refine and verify the specifications and product functionality.  Divide labor and responsibilities to help the project succeed.  Help out on whatever development needs extra man-power as needed.  Clarify and solidify project requirements.

**Chief Architect & QA:**
Synthesize the ideas of the developers and decide the high-level architecture of the application, the tools to be used and the standards that will guide development. Write integration tests and black box unit tests.

**Backend API Developer:** Responsible for creating the architecture and the public interface of the Web API Server. This consists primarily of developing the adapters between HTTP requests and method calls to the Backend Middleware. This position has a heavy emphasis on security, primarily in the form of user input validation, but also involving user authentication and management of user permissions.

**Backend Middleware Developer:**
Responsible for making sure that user and all related information are stored in a secure database. Also make sure that information can be retrieved in a timely fashion. Will be responsible for implementing the interface to the Web API in a manner that allows easy swapping of backend database should the need arise. 

**UX/UI Designer and Developer:** making sure the User Interface is simple, clean and easy to use. Design and implement the layout so it works both in desktop and mobile environment. 

**Front End Developer and Git Chief:** implements the user interface based on the designs and specifications. Reviews pull requests to ensure compatibility, uniformity, and correctness. 

**Front End Developer:** implements the user interface based on the designs and specifications.  Provides useful documentation for all code produced.  Provides design feedback and helps in planning the Front End functionality.

## Team Members

1. Mike Liddle
2. Jacob Easley
3. Charles Tolley
4. Arthur Buck
5. Shawn Li
6. Edward A. Portela
7. Jonathon Meng