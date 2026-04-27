# Tests and Assertions

## What are Tests?

Tests in Postman are JavaScript code that runs **after** a request receives a response. They allow you to:
- Validate response data
- Check status codes
- Verify response times
- Assert response structure
- Automate API testing
- Ensure API reliability

## When to Use Tests

- Validate API responses
- Check for expected data
- Verify error handling
- Monitor API performance
- Automate regression testing
- Ensure API contracts are met

## Accessing Tests

### Add Tests to a Request
1. Open a request
2. Click "Tests" tab
3. Write JavaScript test code
4. Tests run automatically after receiving response

### Collection-Level Tests
1. Right-click on collection
2. Select "Edit"
3. Click "Tests" tab
4. Add tests
5. Runs after every request in the collection

## Postman Assertions Library

Postman provides built-in assertion functions via `pm.test()`:

### Basic Test Structure
```javascript
pm.test("Test Name", function() {
  // Assertion code here
});
```

### Common Assertions

**Status Code**
```javascript
pm.test("Status code is 200", function() {
  pm.response.to.have.status(200);
});

pm.test("Status code is 200 or 201", function() {
  pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});
```

**Response Time**
```javascript
pm.test("Response time is less than 200ms", function() {
  pm.expect(pm.response.responseTime).to.be.below(200);
});
```

**Response Body Contains**
```javascript
pm.test("Response body contains user", function() {
  pm.expect(pm.response.text()).to.include("user");
});
```

**JSON Value**
```javascript
pm.test("User ID is correct", function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData.id).to.eql(1);
});
```

**Header Value**
```javascript
pm.test("Content-Type is present", function() {
  pm.response.to.have.header("Content-Type");
});

pm.test("Content-Type is JSON", function() {
  pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json");
});
```

## Practical Examples

### Example 1: Validate Status Code
```javascript
pm.test("Status code is 200", function() {
  pm.response.to.have.status(200);
});
```

### Example 2: Validate Response Structure
```javascript
pm.test("Response has correct structure", function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property("id");
  pm.expect(jsonData).to.have.property("name");
  pm.expect(jsonData).to.have.property("email");
});
```

### Example 3: Validate Data Types
```javascript
pm.test("Data types are correct", function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData.id).to.be.a("number");
  pm.expect(jsonData.name).to.be.a("string");
  pm.expect(jsonData.isActive).to.be.a("boolean");
});
```

### Example 4: Validate Array Length
```javascript
pm.test("Users array has at least one item", function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData).to.be.an("array");
  pm.expect(jsonData.length).to.be.above(0);
});
```

### Example 5: Validate Specific Value
```javascript
pm.test("User name is John", function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData.name).to.eql("John Doe");
});
```

### Example 6: Validate Nested Data
```javascript
pm.test("Address has correct zip code", function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData.address.zipCode).to.eql("12345");
});
```

### Example 7: Validate Error Response
```javascript
pm.test("Error message is correct", function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData.error).to.eql("Invalid credentials");
  pm.expect(jsonData.code).to.eql(401);
});
```

### Example 8: Validate Response Schema
```javascript
pm.test("Response matches schema", function() {
  const jsonData = pm.response.json();
  const schema = {
    type: "object",
    properties: {
      id: { type: "number" },
      name: { type: "string" },
      email: { type: "string" }
    },
    required: ["id", "name", "email"]
  };
  
  const tv4 = require('tv4');
  pm.expect(tv4.validate(jsonData, schema)).to.be.true;
});
```

### Example 9: Set Variable from Response
```javascript
pm.test("Extract and save user ID", function() {
  const jsonData = pm.response.json();
  pm.environment.set("user_id", jsonData.id);
});
```

### Example 10: Chain Requests
```javascript
pm.test("Save response for next request", function() {
  const jsonData = pm.response.json();
  pm.environment.set("user_data", JSON.stringify(jsonData));
});
```

## Chai Assertion Library

Postman uses Chai BDD style assertions:

### Style Options

**Expect Style (Recommended)**
```javascript
pm.expect(actual).to.equal(expected);
```

**Should Style**
```javascript
actual.should.equal(expected);
```

### Common Chai Assertions

**Equality**
```javascript
pm.expect(value).to.equal(expected);
pm.expect(value).to.eql(expected); // Deep equality
pm.expect(value).to.be.above(10);
pm.expect(value).to.be.at.least(10);
pm.expect(value).to.be.below(100);
pm.expect(value).to.be.at.most(100);
```

**Type Checks**
```javascript
pm.expect(value).to.be.a("string");
pm.expect(value).to.be.an("array");
pm.expect(value).to.be.a("number");
pm.expect(value).to.be.a("boolean");
pm.expect(value).to.be.null;
pm.expect(value).to.be.undefined;
```

**Existence**
```javascript
pm.expect(value).to.exist;
pm.expect(value).to.be.ok;
pm.expect(value).to.be.true;
pm.expect(value).to.be.false;
```

**String Assertions**
```javascript
pm.expect(string).to.include("substring");
pm.expect(string).to.match(/regex/);
pm.expect(string).to.have.lengthOf(10);
pm.expect(string).to.startWith("prefix");
pm.expect(string).to.endWith("suffix");
```

**Array Assertions**
```javascript
pm.expect(array).to.be.an("array");
pm.expect(array).to.have.lengthOf(5);
pm.expect(array).to.include(item);
pm.expect(array).to.have.members([1, 2, 3]);
pm.expect(array).to.be.empty;
```

**Object Assertions**
```javascript
pm.expect(object).to.have.property("key");
pm.expect(object).to.have.property("key", "value");
pm.expect(object).to.have.keys(["key1", "key2"]);
pm.expect(object).to.be.empty;
pm.expect(object).to.deep.equal(expected);
```

## Working with Response Data

### Parse JSON Response
```javascript
const jsonData = pm.response.json();
```

### Parse XML Response
```javascript
const xmlData = pm.response.xml();
```

### Parse HTML Response
```javascript
const htmlData = pm.response.html();
```

### Get Response as Text
```javascript
const textData = pm.response.text();
```

### Get Response Headers
```javascript
const contentType = pm.response.headers.get("Content-Type");
const allHeaders = pm.response.headers.all();
```

### Get Response Cookies
```javascript
const cookies = pm.response.cookies.all();
```

## Advanced Testing

### Data-Driven Testing
```javascript
// Test with data from CSV/JSON file
const testData = pm.iterationData.get("username");
pm.test(`Test for user ${testData}`, function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData.username).to.eql(testData);
});
```

### Conditional Tests
```javascript
pm.test("Conditional test", function() {
  const jsonData = pm.response.json();
  if (jsonData.status === "active") {
    pm.expect(jsonData.lastLogin).to.exist;
  }
});
```

### Loop Through Array
```javascript
pm.test("All users have emails", function() {
  const jsonData = pm.response.json();
  jsonData.forEach(user => {
    pm.expect(user.email).to.include("@");
  });
});
```

### Retry Failed Tests
```javascript
const maxRetries = 3;
let retryCount = 0;

function testWithRetry() {
  pm.test("Test with retry", function() {
    const jsonData = pm.response.json();
    if (jsonData.status !== "success" && retryCount < maxRetries) {
      retryCount++;
      setTimeout(testWithRetry, 1000);
    } else {
      pm.expect(jsonData.status).to.eql("success");
    }
  });
}

testWithRetry();
```

## Test Results

### Viewing Results
- Test results appear in the "Test Results" tab
- Green checkmark = passed
- Red X = failed
- Click on test to see error details

### Collection Runner Results
- Run entire collection to see all test results
- Export results as HTML or JSON
- View pass/fail statistics

### Newman CLI Results
- Run tests from command line
- Generate JUnit XML for CI/CD
- Integrate with build pipelines

## Best Practices

### Test Organization
- Group related tests together
- Use descriptive test names
- Keep tests focused and simple
- One assertion per test (usually)

### Test Coverage
- Test happy path (success scenarios)
- Test error cases
- Test edge cases
- Test validation rules

### Maintainability
- Use variables for expected values
- Reuse common test logic
- Document complex tests
- Keep tests independent

### Performance
- Avoid expensive operations in tests
- Use efficient assertions
- Don't over-test simple things
- Focus on critical functionality

## Common Test Scenarios

### CRUD Operations
```javascript
// POST - Create
pm.test("Resource created successfully", function() {
  pm.response.to.have.status(201);
  const jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property("id");
  pm.environment.set("resource_id", jsonData.id);
});

// GET - Read
pm.test("Resource retrieved successfully", function() {
  pm.response.to.have.status(200);
  const jsonData = pm.response.json();
  pm.expect(jsonData.id).to.eql(pm.environment.get("resource_id"));
});

// PUT - Update
pm.test("Resource updated successfully", function() {
  pm.response.to.have.status(200);
  const jsonData = pm.response.json();
  pm.expect(jsonData.name).to.eql("Updated Name");
});

// DELETE - Delete
pm.test("Resource deleted successfully", function() {
  pm.response.to.have.status(204);
});
```

### Authentication
```javascript
pm.test("Authentication successful", function() {
  pm.response.to.have.status(200);
  const jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property("token");
  pm.environment.set("auth_token", jsonData.token);
});
```

### Pagination
```javascript
pm.test("Pagination works correctly", function() {
  const jsonData = pm.response.json();
  pm.expect(jsonData.data).to.be.an("array");
  pm.expect(jsonData.data.length).to.be.at.most(jsonData.perPage);
  pm.expect(jsonData.page).to.be.a("number");
});
```

### Error Handling
```javascript
pm.test("Error response is correct", function() {
  pm.response.to.have.status(400);
  const jsonData = pm.response.json();
  pm.expect(jsonData).to.have.property("error");
  pm.expect(jsonData.error).to.not.be.empty;
});
```

## Practice Exercise

Create tests for a user API:

1. **GET /users** - Test that:
   - Status is 200
   - Response is an array
   - Each user has id, name, email

2. **GET /users/1** - Test that:
   - Status is 200
   - User ID is 1
   - User has required fields

3. **POST /users** - Test that:
   - Status is 201
   - Response has new user ID
   - Save ID for next request

4. **PUT /users/1** - Test that:
   - Status is 200
   - User data is updated

5. **DELETE /users/1** - Test that:
   - Status is 204 or 200

## Tips

- Start with simple tests
- Use descriptive test names
- Check the Postman Console for debugging
- Run tests in Collection Runner for automation
- Export test results for documentation
- Keep tests independent of each other
- Use environment variables for dynamic data

---
*Last updated: April 2026*
