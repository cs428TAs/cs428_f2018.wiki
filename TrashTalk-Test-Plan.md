## General

The purpose of this document is to describe the minimum testing policy that will be followed by the developers of the TrashTalk web client.

### Code Reviews

- Every pull request must be reviewed by a developer on the same team as the implementer, the chief architect or the project manager.

### Performance Testing

- By default, Selenium tests will only wait five seconds for a page to render. This time limit can be adjusted on a page-by-page basis as deemed necessary by at least two team members.
- This semester, there will be no automated testing for load caused by concurrent requests.

## Client

### Component Tests

- Every component that renders HTML elements will have unit tests that test whether the component renders the expected HTML elements (including values) for the props it is expected to handle.
- Components that render DOM elements must be functional - the output must depend solely upon the passed props.
- Since the HTML output of a component usually cannot be predicted before the component is implemented, component tests will be written after implementation.
- Component tests will be written by the implementer of the component, unless another person agrees to write the tests.

### State Tests

- Every function that alters a component's state will have unit tests that test whether, given a current state and input, the resultant state is expected.
- Functions that alter state must be pure functions.

### Browser Tests

- Selenium tests will be written to test for the presence of all elements that should be rendered regardless of dynamic data.
- Output that depends upon dynamic data will be tested manually by the implementer and the reviewer.

## Server

### Unit Tests

- Before submitting a pull request, the implementer of a resource, controller, model or database plugin will write tests that they believe demonstrate the module's conformity with the documented API and prevent regression.
- After a pull request is submitted, the QA lead will review the tests, attempt to find cases that are not handled by the existing tests, and add tests for those cases.
- If the module fails a new test, the implementer must fix the bug in the module or consult with the QA lead to correct the test.

### Integration Tests
- The QA lead will write tests for every endpoint of the HTTP API.
- While Flask is being used, PyTest and the Flask application test client will be used to test HTTP endpoints.