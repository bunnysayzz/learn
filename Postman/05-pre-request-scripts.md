# Pre-request Scripts

## What are Pre-request Scripts?

Pre-request scripts are JavaScript code that runs **before** an HTTP request is sent. They allow you to:
- Dynamically modify requests
- Set variables and headers
- Generate timestamps or random data
- Handle authentication
- Perform calculations
- Debug and log information

## When to Use Pre-request Scripts

- Setting authentication tokens
- Generating dynamic headers
- Calculating request signatures
- Adding timestamps
- Creating random test data
- Modifying request parameters
- Logging debug information
- Chaining requests (using data from previous responses)

## Accessing Pre-request Scripts

### Add Pre-request Script
1. Open a request
2. Click "Pre-request Script" tab
3. Write JavaScript code
4. Script runs automatically before sending request

### Collection-Level Pre-request Scripts
1. Right-click on collection
2. Select "Edit"
3. Click "Pre-request Script" tab
4. Add script
5. Runs before every request in the collection

## Postman Sandbox API

Postman provides a JavaScript sandbox with built-in objects and methods:

### pm Object
The main object for interacting with Postman:

```javascript
pm // Access Postman's API
pm.environment // Environment variables
pm.globals // Global variables
pm.collectionVariables // Collection variables
pm.request // Current request details
pm.variables // All variables
```

### Common Methods

**Setting Variables**
```javascript
pm.environment.set("key", "value");
pm.globals.set("key", "value");
pm.collectionVariables.set("key", "value");
```

**Getting Variables**
```javascript
const value = pm.environment.get("key");
const value = pm.globals.get("key");
const value = pm.variables.get("key");
```

**Sending Requests**
```javascript
pm.sendRequest("https://api.example.com", (err, res) => {
  console.log(res.json());
});
```

## Practical Examples

### Example 1: Add Timestamp Header
```javascript
// Add current timestamp to headers
const timestamp = Date.now();
pm.request.headers.add({
  key: "X-Timestamp",
  value: timestamp.toString()
});
```

### Example 2: Generate Random ID
```javascript
// Generate random user ID
const randomId = Math.floor(Math.random() * 1000);
pm.environment.set("user_id", randomId);
```

### Example 3: Set Authorization Header
```javascript
// Get token from environment
const token = pm.environment.get("access_token");

// Add Bearer token to headers
pm.request.headers.add({
  key: "Authorization",
  value: `Bearer ${token}`
});
```

### Example 4: Calculate HMAC Signature
```javascript
// Calculate signature for API request
const crypto = require('crypto-js');
const secret = pm.environment.get("api_secret");
const timestamp = Date.now();
const payload = pm.request.url.toString() + timestamp;

const signature = crypto.HmacSHA256(payload, secret).toString();
pm.environment.set("signature", signature);
pm.request.headers.add({
  key: "X-Signature",
  value: signature
});
```

### Example 5: Generate UUID
```javascript
// Generate UUID v4
function uuidv4() {
  return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
    const r = Math.random() * 16 | 0;
    const v = c === 'x' ? r : (r & 0x3 | 0x8);
    return v.toString(16);
  });
}

const requestId = uuidv4();
pm.environment.set("request_id", requestId);
pm.request.headers.add({
  key: "X-Request-ID",
  value: requestId
});
```

### Example 6: Auto-refresh Token
```javascript
// Check if token is expired
const token = pm.environment.get("access_token");
const expiry = pm.environment.get("token_expiry");

if (!token || Date.now() > expiry) {
  // Send request to get new token
  const authRequest = {
    url: "https://api.example.com/auth/refresh",
    method: "POST",
    header: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${pm.environment.get("refresh_token")}`
    },
    body: {
      mode: "raw",
      raw: JSON.stringify({ refresh_token: pm.environment.get("refresh_token") })
    }
  };

  pm.sendRequest(authRequest, (err, res) => {
    if (err) {
      console.log(err);
    } else {
      const response = res.json();
      pm.environment.set("access_token", response.access_token);
      pm.environment.set("token_expiry", Date.now() + response.expires_in * 1000);
    }
  });
}
```

### Example 7: Modify Request URL
```javascript
// Add query parameter dynamically
const userId = pm.environment.get("user_id");
const currentUrl = pm.request.url.toString();

if (!currentUrl.includes("userId")) {
  pm.request.url.addQueryParams("userId=" + userId);
}
```

### Example 8: Generate Random User Data
```javascript
// Generate random user data for testing
const firstNames = ["John", "Jane", "Bob", "Alice", "Charlie"];
const lastNames = ["Smith", "Doe", "Johnson", "Williams", "Brown"];

const randomFirst = firstNames[Math.floor(Math.random() * firstNames.length)];
const randomLast = lastNames[Math.floor(Math.random() * lastNames.length)];
const randomEmail = `${randomFirst.toLowerCase()}.${randomLast.toLowerCase()}@example.com`;

pm.environment.set("first_name", randomFirst);
pm.environment.set("last_name", randomLast);
pm.environment.set("email", randomEmail);
```

### Example 9: Debug Logging
```javascript
// Log request details for debugging
console.log("Request URL:", pm.request.url.toString());
console.log("Request Method:", pm.request.method);
console.log("Headers:", pm.request.headers);
console.log("Environment:", pm.environment.get("current_env"));
```

### Example 10: Chain Requests
```javascript
// Get data from previous request and use it
const previousResponse = pm.environment.get("previous_response");
if (previousResponse) {
  const data = JSON.parse(previousResponse);
  pm.environment.set("user_id", data.id);
}
```

## Working with Request Object

### Access Request Details
```javascript
// Request URL
const url = pm.request.url;

// Request method
const method = pm.request.method;

// Request headers
const headers = pm.request.headers;

// Request body
const body = pm.request.body;
```

### Modify Request
```javascript
// Add header
pm.request.headers.add({
  key: "X-Custom-Header",
  value: "CustomValue"
});

// Remove header
pm.request.headers.remove("X-Old-Header");

// Update header
pm.request.headers.upsert({
  key: "X-Updated-Header",
  value: "NewValue"
});
```

## Working with Environment and Globals

### Environment Variables
```javascript
// Set variable
pm.environment.set("my_var", "value");

// Get variable
const value = pm.environment.get("my_var");

// Check if variable exists
if (pm.environment.has("my_var")) {
  console.log("Variable exists");
}

// Unset variable
pm.environment.unset("my_var");

// Clear all environment variables
pm.environment.clear();
```

### Global Variables
```javascript
// Set global variable
pm.globals.set("global_var", "value");

// Get global variable
const value = pm.globals.get("global_var");

// Unset global variable
pm.globals.unset("global_var");
```

## Sending Requests from Scripts

### Basic Request
```javascript
pm.sendRequest("https://api.example.com/data", (err, res) => {
  if (err) {
    console.log(err);
  } else {
    console.log(res.json());
  }
});
```

### POST Request with Body
```javascript
const options = {
  url: "https://api.example.com/users",
  method: "POST",
  header: {
    "Content-Type": "application/json"
  },
  body: {
    mode: "raw",
    raw: JSON.stringify({
      name: "John Doe",
      email: "john@example.com"
    })
  }
};

pm.sendRequest(options, (err, res) => {
  if (err) {
    console.log(err);
  } else {
    pm.environment.set("user_id", res.json().id);
  }
});
```

## Libraries Available

Postman includes several JavaScript libraries:

### Lodash
```javascript
// Lodash is available
const _ = require('lodash');
const users = [{id: 1, name: 'John'}, {id: 2, name: 'Jane'}];
const user = _.find(users, {id: 1});
```

### CryptoJS
```javascript
// CryptoJS for encryption
const CryptoJS = require('crypto-js');
const encrypted = CryptoJS.AES.encrypt("message", "secret");
```

### Moment.js
```javascript
// Moment.js for date manipulation
const moment = require('moment');
const formattedDate = moment().format('YYYY-MM-DD');
```

### tv4 (JSON Schema Validator)
```javascript
// Validate JSON schema
const tv4 = require('tv4');
const isValid = tv4.validate(data, schema);
```

## Best Practices

### Code Organization
- Keep scripts clean and readable
- Add comments for complex logic
- Use functions for reusable code
- Handle errors gracefully

### Performance
- Avoid unnecessary computations
- Cache expensive operations
- Use async operations carefully
- Don't make too many nested requests

### Debugging
- Use console.log() extensively
- Check variable values
- Verify request modifications
- Test scripts independently

### Security
- Never hardcode sensitive data
- Use environment variables for secrets
- Be careful with eval()
- Validate user input

## Common Use Cases

### Authentication
- OAuth token refresh
- API key generation
- Signature calculation
- Session management

### Data Generation
- Random test data
- Timestamps and UUIDs
- Sequential IDs
- Fake user profiles

### Request Modification
- Dynamic headers
- URL parameter injection
- Body transformation
- Content negotiation

### Debugging
- Request logging
- Variable inspection
- Response preview
- Error tracking

## Practice Exercise

1. Create a pre-request script that:
   - Generates a random user ID
   - Sets it as an environment variable
   - Adds a custom header with the current timestamp

2. Create a script that:
   - Checks if an access token exists
   - If not, sends a login request
   - Saves the token to environment variables

3. Create a script that:
   - Generates a UUID
   - Adds it as a request header
   - Logs the request details to console

## Tips

- Test scripts with the "Send" button
- Use console.log() for debugging
- Check the Postman Console (View > Show Postman Console)
- Keep scripts simple and focused
- Reuse common functions in collection-level scripts
- Document complex scripts with comments

---
*Last updated: April 2026*
