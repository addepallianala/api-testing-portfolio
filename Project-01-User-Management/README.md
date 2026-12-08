# Project 01 – User Management API Testing

## Project Overview
This project demonstrates practical API testing using Postman and JSONPlaceholder.

**API Base URL:** https://jsonplaceholder.typicode.com

## Objectives
- Test GET, POST, PUT, PATCH and DELETE methods.
- Validate HTTP status codes.
- Validate JSON response fields and data types.
- Perform positive and negative testing.
- Write automated JavaScript assertions.

## API Requests

| Request | Method | Endpoint |
|---|---|---|
| Get all users | GET | /users |
| Get single user | GET | /users/1 |
| Create user | POST | /users |
| Update user | PUT | /users/1 |
| Update email | PATCH | /users/1 |
| Delete user | DELETE | /users/1 |

## Tools Used
- Postman
- JavaScript
- JSON
- GitHub

## Testing Activities
- Status code validation
- Response body validation
- Data type validation
- Positive testing
- Negative testing
- Request chaining
- Environment variable usage

## Important Note
JSONPlaceholder is a mock testing API. Write operations are simulated and do not permanently update its database.

## Test Execution Results

The Postman Collection Runner was used to execute the API test collection.

| Result | Count |
|---|---:|
| Total tests | 26 |
| Passed | 26 |
| Failed | 0 |

**Overall Result:** All 26 tests passed successfully.



## Learning Outcomes
This project helped me understand REST API testing, Postman request creation, automated response validation, variables, environments.
