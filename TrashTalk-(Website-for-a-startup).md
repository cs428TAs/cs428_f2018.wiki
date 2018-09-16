## TrashTalk Background:

TrashTalk is a BYU startup aimed at making waste and recycling collection more efficient and more sustainable using Internet of Things technology. We create sensors that monitor the fullness of containers and dumpsters and use that data to provide collection optimization reducing unnecessary pickups and routes and thereby reducing collection costs.

Currently, the sensors report data via a cloud service called Particle.io. Particle has API’s but typically we’ve used webhooks to send the sensor data when they report, in JSON format.
We need a website that is well built and can scale up to help customers use this data.

## Requirements:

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

## Interested Individuals

1. Mike Liddle
2. Jacob Easley
3. Charles Tolley
4. Charlie Oliverson
5. Shawn Li
6. Edward A. Portela