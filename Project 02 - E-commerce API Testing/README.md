## Project 02 – E-commerce API Testing

### Project Overview
Tested the DummyJSON E-commerce API using Postman to validate product management functionality.

### API Tested
- Base URL: https://dummyjson.com
- Tool: Postman
- Environment: E-commerce - Practice

### Testing Activities
- Retrieve all products and individual products
- Validate non-existing product responses (404)
- Retrieve product categories
- Search products
- Filter products by category
- Sort products by ascending and descending price
- Test product limits and pagination
- Create products using POST
- Update products using PUT and PATCH
- Delete products using DELETE

### Test Execution Results

The Postman Collection Runner was used to execute the complete test collection.

| Result | Count |
|---|---:|
| Total tests | 75 |
| Passed | 75 |
| Failed | 0 |

**Overall Result:** All 75 tests passed successfully.

### Important Note
DummyJSON is a practice API. POST, PUT, PATCH and DELETE operations simulate changes and do not permanently modify the database.

### Learning Outcomes
- Practised HTTP methods and status codes
- Validated JSON objects, arrays and data types
- Used Postman JavaScript assertions
- Tested search, filtering, sorting and pagination
- Executed automated API tests using Collection Runner
