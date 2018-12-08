# TrashTalk Background:

TrashTalk is a BYU startup aimed at making waste and recycling collection more efficient and more sustainable using Internet of Things technology. We create sensors that monitor the fullness of containers and dumpsters and use that data to provide collection optimization reducing unnecessary pickups and routes and thereby reducing collection costs.

Currently, the sensors report data via a cloud service called Particle.io. Particle has API’s but typically we’ve used webhooks to send the sensor data when they report, in JSON format.
We need a website that is well built and can scale up to help customers use this data.

## Requirements

### Version 0:

#### Front-End
* Secure Log-in screen
    * Error notification on invalid attempts
* Map view of containers
    * See wireframes
* List view of containers and current status
    * See wireframes
    * List will show user-friendly name and fill-level
* **All pages must be mobile friendly**

#### Back-End
* Persistent Users
    * User must have unique ID
    * User must have a password in the DB
* Authentication endpoint
    * Secure way to send Username and password and get a token back
    * Token is then used for future authentication until expiration
    * Look into Flask's built-in sessions
* Container endpoint
    * Must be authenticated
    * User can only access their company's container information
    * General endpoint returns a list of summarized data
* Migrate current sensor data from firebase to Amazon RDS
    * Setup RDS instance and endpoint
    * Setup table structures to match current sensor data schema

### Version 0.1:

#### Front-End
* Editable list of containers
* Ability to add/remove containser to/from routes

#### Back-End
* Route endpoint
* API for sensors to report data to Amazon RDS

### Version 1.0:

#### Front-End
* Editable list of users for admin-role users
* Editable list of routes
* User settings page
* Alerts for disfunctional Sensors

#### Back-End
* Settings endpoint
* User endpoint
    * General information on User(name, email, contact, etc)
    * User Role
* Role-based resource access control
    * Difference between admin users and normal users
    * Admins can access users endpoint, users can only access their own
    * Admins can edit containers, normal users can only view
* Automated Alerts

### Demos

* 11/11/2018 - Version 0 (stretch goal of Version 0.1)
* 12/09/2018 - Version 0.1 (with as much of Version 1.0 as possible)

***

## Status reports:

1. [Status Report 1](https://drive.google.com/open?id=1tVyKj06c-P-MPFqZxn4qVR6YupNmVYG3seu5ipISqPY)
2. [Status Report 2](https://docs.google.com/spreadsheets/d/1WGfN7mOBMsOuHEmAKyczFufJiyBvZvWx4PuaJuA6c3A/edit?usp=sharing)
3. [Status Report 3](https://docs.google.com/spreadsheets/d/1Mb68OVltrR8PmVaskBpUdZIXouTWium2nfCFnwYZTYc/edit?usp=sharing)
4. [Status Report 4](https://docs.google.com/spreadsheets/d/1s8_eBajrcEhLO6dxxAS_9-wT9dOkhKBXQTjhOxrapVQ/edit?usp=sharing)
5. [Status Report 5](https://docs.google.com/spreadsheets/d/1gU2RyIuKrF4IZe09z-IcLeeSg3SDB_B7la2j7s5kWJE/edit?usp=sharing)
6. [Status Report 6](https://docs.google.com/spreadsheets/d/1hwRes4evCF4beBQCQ__0uwpRZ_oyENcP0F527GfOlRc/edit?usp=sharing)
7. [Status Report 7](https://docs.google.com/spreadsheets/d/17A42fcchXWgKNZNC83VEo5c4tIwkzWlw5LhuQNBPlP8/edit?usp=sharing)
8. [Status Report 8](https://docs.google.com/spreadsheets/d/1lmkdkFPAzBoWZErLZZcbzapGUWTFHzxq5HbAXcT62Ng/edit?usp=sharing)
9. [Status Report 9](https://docs.google.com/spreadsheets/d/1dOdQ1VGNWsIfKKod66gCzjN-YDmEn_4JyClJpVaBBUQ/edit?usp=sharing)
10. [Status Report 10](https://docs.google.com/spreadsheets/d/1ZMP3sYm4VzYeTVfP26UWT1RsFlRtG40mvDUPUZ1B9QE/edit?usp=sharing)

## Demo

[Nov. 12 Demo](http://ec2-18-188-233-167.us-east-2.compute.amazonaws.com/)

[Dec. 8 Demo](http://ec2-18-188-233-167.us-east-2.compute.amazonaws.com/)

## PERT/Gantt charts

* [Gantt Chart](https://docs.google.com/spreadsheets/d/1cL4AqlakKrsczNa2jdzAe2mt8lXowx1iSD_1mmiBSTU/edit?usp=sharing)
* [PERT Chart](http://mikeliddle.com/assets/TrashTalkPERT.pdf) please excuse the pdf format, MS Project exports wierd.
* [Project File](http://mikeliddle.com/assets/TrashTalk.mpp) - this will download the project file.

## Architecture/Design
[TrashTalk Architecture & Design](https://github.com/cs428TAs/cs428_f2018/wiki/TrashTalk-Architecture-&-Design)

## Test Plan
[TrashTalk Test Plan](https://github.com/cs428TAs/cs428_f2018/wiki/TrashTalk-Test-Plan)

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