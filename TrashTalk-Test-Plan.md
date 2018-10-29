The purpose of this document is to describe the minimum testing policy that will be followed by the developers of the TrashTalk web client and a high-level description of the tests to be written.

## General

### Code Reviews

- Every pull request must be reviewed by a developer on the same team as the implementer, the chief architect or the project manager.

### Performance Testing

- By default, Selenium tests will only wait five seconds for a page to render. This time limit can be adjusted on a page-by-page basis as deemed necessary by at least two team members.
- This semester, there will be no automated testing for load caused by concurrent requests.

### User Acceptance Testing

- One week before each demonstration, TrashTalk owners will use the application and report any undesired or missing behaviors.

## Client

### Component Tests

- Every component that renders HTML elements will have unit tests that test whether the component renders the expected HTML elements (including values) for the props it is expected to handle.
- Components that render DOM elements must be functional - the output must depend solely upon the passed props.
- Since the HTML output of a component usually cannot be predicted before the component is implemented, component tests will be written after implementation.
- Component tests will be written by the implementer of the component, unless another person agrees to write the tests.

#### Specific Components

- Login
  - If no props are passed, an empty login form should be rendered.
  - If errors are passed, the errors should be displayed along with the login form.
    - Characters that might not be interpreted as text in error messages are escaped.
  - If a username is passed, it should be the default value in the username field of the form.
  - Other props should be ignored.
- Container List / Detailed Container List
  - If an empty containers array is passed, a message should appear.
  - If a container is missing a field, the other fields and containers should render correctly.
  - Passed errors should be displayed in the appropriate locations.
  - Errors in date conversion should be handled gracefully.
- Detailed Container List
  - If a sensor is missing a field, the other fields and sensors should render correctly.

### State Tests

- Every function that alters a component's state will have unit tests that test whether, given a current state and input, the resultant state is expected.
- Functions that alter state must be pure functions.

#### Specific Wrappers

- Container List
  - Adding containers to the state (pagination) should not delete the previously-added containers.
  - If a null reference is passed, the reference should not be added to the containers.
  - Errors that are not container-specific should be added to the component's errors, not the containers.

### Browser Tests

- Selenium tests will be written to test for the presence of all elements that should be rendered regardless of dynamic data.
- Output that depends upon dynamic data will be tested manually by the implementer and the reviewer.

#### Specific Pages

- /login
  - Errors should be updated after each failed login attempt.
  - The username field should contain the previous input after failed login attempts.
  - The password field should be reset after failed login attempts.
  - A successful login attempt should navigate to /overview.
  - The submit button should be disabled if the username or password field do not meet the minimum character requirements. Otherwise, the submit button should be enabled.
    - Notably, the submit button should become disabled if, after an edit, the username or password field no longer meet the minimum character requirements.
- /overview
  - There should be a map element, a table element and navigation.
  - If there is not at least one table entry, there should be an error message.
  - Clicking the Containers link should navigate to /containers.
  - Clicking Log Out should navigate to /login.
- /containers
  - There should be a table element and navigation.
  - If there is not at least one table entry, there should be an error message.
  - Clicking a table entry should cause there to be an unhidden sensor entry below.
  - Clicking the Overview link should navigate to /overview.
  - Clicking Log Out should navigate to /login.

## Server

### Unit Tests

- Before submitting a pull request, the implementer of a resource, controller, model or database plugin will write tests that they believe demonstrate the module's conformity with the documented API and prevent regression.
- After a pull request is submitted, the QA lead will review the tests, attempt to find cases that are not handled by the existing tests, and add tests for those cases.
- If the module fails a new test, the implementer must fix the bug in the module or consult with the QA lead to correct the test.

### Integration Tests
- The QA lead will write tests for every endpoint of the HTTP API.
- While Flask is being used, PyTest and the Flask application test client will be used to test HTTP endpoints.

#### Specific Endpoints

- POST /auth
  - Valid credentials should result in a 200 response.
  - Invalid credentials should result in a 401 response and an error message.
- GET /containers
  - Only authenticated users can retrieve containers.
  - Only containers owned by the user's company should be returned.
  - All containers owned by the user's company should be returned.
- GET /routes
  - Only authenticated users can retrieve routes.
  - Only routes owned by the user's company should be returned.
  - All routes owned by the user's company should be returned.
- POST/PUT /route
  - Only authenticated users can create routes.
  - Routes may only have containers owned by the user's company.