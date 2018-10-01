## TrashTalk Background:

TrashTalk is a BYU startup aimed at making waste and recycling collection more efficient and more sustainable using Internet of Things technology. We create sensors that monitor the fullness of containers and dumpsters and use that data to provide collection optimization reducing unnecessary pickups and routes and thereby reducing collection costs.

Currently, the sensors report data via a cloud service called Particle.io. Particle has API’s but typically we’ve used webhooks to send the sensor data when they report, in JSON format.
We need a website that is well built and can scale up to help customers use this data.



## Requirements:

### Main Goal: Cater to BYU's needs
 * 19 compactors (can't really have routes, but there can be a swap option)
 * 30 or so cardboard containers
 * 50 or so sensors that BYU could use from their app.

### MVP:
* Admin portal
  * CRUD on containers
  * CRUD on sensors and attach to containers
  * Alerts of bad sensors
* Map and sorted list of sensors
  * Sort by 
  * Organized visual list of sensors with important information

### Additional Features (Time permitting):

* Need to split up dumpsters into efficient driving zones.

* Administrative portal updates
  * How are sensors working?
  * How are the battery levels?
  * See what customers see (view as option)

* Automated Routes that can be sent to drivers to assign daily work
  * Based on zones and how full they are.
  * Editable routes
    
* Analyze trends in dumpsters
  * 80% and fills fast, pick up today.
  * 80% and fills slow, maybe tomorrow.
  * Automated Alerts 

* Automatic email to customer when container is added to route

* Monthly report with billing

## Other Requirements:
* The Website needs to have a secure login for different users of an organization to log on and use.
* The Website is mobile friendly and can be used on smart phones and tablets.
* The Website has a dashboard where a manager could view all the current containers, with the sensor readings and see the following:
 * A map with each container (can zoom the map and click on different containers to view more info) Map should have marks for the containers that are color coded with fullness category.
 * An expandable view of zones and routes within those zones.
 * The Routes/zones should also be editable by users.
* Containers have at least one sensor, but sometimes multiple.
* Each sensor has a unique factory identifier, but is also given a TrashTalk ID name
* Each Container has a unique TrashTalk Identifier as well.
* Containers are categorized into 25% or less full, 50% or less full, 50-75% 75-90%, and above 90% as completely full.
* Collection routes are automatically generated based on fullness and zones.
* Routes are editable, but they are submitted for a service request, and then can be marked and submitted as completed.

	
## How do the sensors work?
* TrashTalk configures how often they report
* Two readings give you 80-95% of the time what's happening in the dumpster.
* Currently reporting to Particle.io
  * May switch cloud services in future
  * Currently reporting to firebase
    * Probably will want to switch to a relational database, like MySQL or MariaDB
  * Switch to Vue or React

## Status reports:

[Status Report 1](https://drive.google.com/open?id=1tVyKj06c-P-MPFqZxn4qVR6YupNmVYG3seu5ipISqPY)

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