# Front Matter

The TrashTalk web application will be the web browser client used by customers to view the status of their containers and manage their collection routes. The application is expected to be later expanded to be an interface through which TrashTalk administrators will perform tasks to manage and assist customers.

The purpose of this document is to provide a description of the design and architecture of the TrashTalk web application that, when followed, will result in a product that meets the functionality and maintainability requirements of the project.

# Conditions of Customer Delight

- Users are securely authenticated.
- Users are able to view information if and only if it is relevant to their role and organization.
- The website is mobile-friendly.
- The route creation process is simple from the perspective of a collector.
- TrashTalk administrators are automatically notified when a sensor is not reporting as expected.

# Client

## Views

- Login (Role: Any)
  - A form that requests the user's username and password.
  - If the user enters a valid username/password combination, they navigate to the appropriate page.
    - If the user is an administrator, they navigate to the Company Overview page.
    - If the user is a driver, they navigate to their Route page.
  - If the user enters an invalid username/password combination, they remain on the login page and an error is displayed indicating the login attempt failed.
- Company Overview (Role: Company Administrator)
  - A Google Maps map with a pin for each container owned by the user's company.
  - A list of containers owned by the company with the following data for each container:
    - The __name__ of the container.
    - The __level__ of the container, which is the percentage of its capacity that is filled.
    - The time the containers level was last __updated__.
      - The user's timezone will be used if it is detected. Otherwise, the company's timezone will be used.
- Detailed Container List (Role: Company Administrator)
  - A list of containers owned by the company with the following data for each container:
    - The __name__ of the container.
    - The __location__ of the container (longitude/latitude).
    - The __level__ of the container, which is the percentage of its capacity that is filled.
    - The __sensors__ in the container.
- Route List (Role: Company Administrator)
  - A list of the company's routes.
    - Each route has a company-unique name.
    - Each route is a list of container names, ordered by collection order.
    - Each route has a button that navigates to the Edit Route page for that route.
    - Each route has an assignment drop-down menu with all the company's drivers and an empty option (not assigned).
      - Collectors already assigned to a route cannot be selected.
  - A button to navigate to the New Route page.
- Edit Route
  - A page on which the user can edit the route name, add/remove containers to the route and change the order of the containers.
  - Changes will only be saved when a save button is clicked by the user.
- New Route (Role: Company Administrator)
  - The Edit Route page, but with not existing route.
  - Empty routes and routes with existing names cannot be created.
- View Route (Role: Driver)
  - Displays the route assigned to the user.
- Navigation
  - From each page, company administrators have links to navigate to the Company Overview, Detailed Container List and Route List pages.
  - From each page, every authenticated user has a button to log out, which destroys the user's session and navigates to the Log In page.

## Technologies & Standards

- [Vue-CLI](https://cli.vuejs.org/)
- [Vue Router](https://router.vuejs.org/)
- [Vue Style Guide](https://vuejs.org/v2/style-guide/)

## Challenges

- Google Maps + Vue integration
- Making route editing mobile friendly

# Server

## Restful API

- Endpoints follow the scheme: /api/v[major].[minor]/[resource]/[parameters]
- Until the MVP if finished, only the minor version is changed.
- After release, breaking changes update the major version. Non-breaking additions update the minor version.

## Request Lifecycle

![Request Lifecycle](https://students.cs.byu.edu/~easleyjb/images/requestlifecycle.jpeg)

- The Flask application instance routes requests to the correct resource/method.
- Flask decorators on the Flask application and resource methods cause middleware to be run before or after certain requests.
- Resources are unaware of the database implementation being used.

### Resources/Endpoints

#### Auth

##### POST /v0.0/auth

Description: Logs in a user\
Role: None\
Request body:
```
{
  "username": "user", <--required
  "password": "password" <--required
}
```
_Successful Response_:\
Status: 200\
Body: Empty

##### DELETE /v0.0/auth
Description: Logs out a user\
Role: Any\
Request body: Empty

_Successful response_:\
Status: 200\
Body: Empty

#### Conatiners

##### GET /v0.0/containers
Description: Retrieves all the containers owned by the authenticated user's company\
Role: Company administrator\

_Successful response_:\
Status: 200\
Body:
```
[
  {
    "id": string,
    "name": string,,
    "level": float,
    "updated": int,
    "location": {
      "lat": float,
      "lon": float
    },
    "sensors": [
      {
        "id": string,
        "name": string
      },
      ...
    ]
  },
  ...
]
```

##### GET /v0.0/container/\<id:string\>
Description: Retrieves the container with the specified ID\
Role: Company administrator (of the company that owns the container)

_Success response_:\
Status: 200\
Body:
```
{
  id: string,
  name: string,
  level: float,
  updated: int,
  location: {
    "lat": float,
    "lon": float
  },
  sensors: [
    {
      id: string,
      name:string
    }
  ]
}
```

#### Routes

##### GET /v0.1/routes
Description: Retrieves all the routes owned by the authenticated user's company.\
Role: Company Administrator

_Successful response:_\
Status: 200\
Body:
```
[
  {
    "id": string,
    "name": string,
    "containers": [
      {
        "id": string,
        "name": string,
        "level": float,
        "updated": int,
        "location": {
          "lat": float,
          "lon": float
        }
      },
      ...
    ]
  },
  ...
]
```

##### POST /v0.1/route
Description: Create a route that will be owned by the authenticated user's company.\
Role: Company Administrator\
Request body:
```
{
  "name": string,
  "containers": [string]
}
```
_Successful response:_\
Status: 200\
Body:
```
{
  "id":string,
  "name": string,
  "containers": [
    {
      "id": string,
      "name": string,
      "level": float,
      "updated": int,
      "location": {
        "lat": float,
        "lon": float
      }
    },
    ...
  ]
}
```
##### PUT /v0.1/route/\<id:string\>
Description: Edit an existing route.\
Role: Company Administrator\
Request body:
```
{
  "name": string,
  "containers": [string] 
}
```
_Successful response:_\
Status: 200\
Body:
```
{
  "name": string,
  "containers": [
    {
      "id": string,
      "name": string,
      "level": float,
      "updated": int,
      "location": {
        "lat": float,
        "lon": float
      }
    },
    ...
  ]
}
```
##### DELETE /v0.1/route/\<id:string\>
Description: Delete a route.\
Role: Company Administrator\
Request body: Empty

_Successful response:_\
Status: 200\
Body: Empty

#### Reports

##### POST /v0.0/report
The protocol for this endpoint is determined by Particle.io.

### Middleware

Middleware's purpose is to avoid duplicate code between resources.

- authenticate
  - Before every request
  - Upon successful authentication, stores the authenticated user in the request.
  - Upon failed authentication, stores ```None``` as the user in the request.
- company_admin_required
  - Before every request only available to company administrators.
  - If the authenticated user is a company administrator, do nothing.
  - If the authenticated user is not a company administrator, respond with status 403.
- driver_required
  - Before every request only available to drivers.
  - If the authenticated user is a driver, do nothing.
  - If the authenticated user is not a driver, respond with status 403.
- close_db
  - Ensures any database connections opened during the request are closed.

## Database Plugins

Database plugins allow the data storage to be changed simply. The only data manipulation that occurs in database plugins is to return data in the format expected by the resource. Database plugin methods return a dictionary or throw an error. The database plugin for each resource is set in the application configuration.

This is an example of how a resource uses the database plugin:

```python
from flask import current_app
...
current_app.db("containers").all({
  'company': company
})
```

*`containers` and `company` are merely example arguments.

## Data Structure

```
Company: {
  id: UUID,
  name: string,
  contact: User,
}
User: {
  id: UUID,
  username: string,
  password: string (hashed),
  name: string,
  email: string,
  phone: string,
  company: Company,
  role: string,
  active: boolean
},
Container: {
  id: UUID,
  name: string,
  location: Location,
  level: float
},
Sensor: {
   id: UUID,
   name: string
},
Report: {
   sensor: UUID,
   time: Timestamp,
   fill: float
},
Location: {
  id: UUID,
  lat: float,
  lon: float
},
Route: {
  id: UUID,
  company: Company,
  driver: User,
  containers: [Container],
  completed: DateTime
}
```

## Technologies & Standards
- [Flask](http://flask.pocoo.org/)
- [Flask-RESTful](https://flask-restful.readthedocs.io/en/latest/)
- [OAuth2](https://oauth.net/2/)
- [MySQL](https://www.mysql.com/)
- [Apache HTTPd](https://httpd.apache.org/)
- [Amazon EC2](https://aws.amazon.com/ec2)
- [PEP 8 Python Style Guide](https://www.python.org/dev/peps/pep-0008/)
- [Particle.io](https://www.particle.io/)

## Challenges

- Authenticating Particle.io (OAuth2)