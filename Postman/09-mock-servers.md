# Mock Servers

## What are Mock Servers?

Mock servers in Postman allow you to:
- Simulate API responses without a real backend
- Test frontend applications independently
- Create API prototypes
- Share API contracts with teams
- Develop in parallel (frontend + backend)
- Test edge cases and error scenarios

## Creating a Mock Server

### From Collection
1. Right-click on collection
2. Select "Mock server"
3. Configure mock server:
   - **Mock server name**
   - **Environment** (optional)
   - **Privacy**: Public or Private
4. Click "Create Mock Server"

### From API
1. Open an API in Postman
2. Click "Mock Servers" tab
3. Click "Add Mock Server"
4. Configure and create

### Mock Server URL
After creation, you'll get a URL like:
```
https://<mock-id>.mock.pstmn.io
```

## Configuring Mock Responses

### Add Example Response
1. Open a request in the collection
2. Send the request to get a real response
3. Click "Save Response"
4. Name the example (e.g., "Success", "Error")
5. Add description
6. Save

### Multiple Examples
- Add multiple examples for different scenarios
- Name them descriptively
- Examples can have different status codes
- Examples can have different response bodies

### Example Configurations

**Success Response**
- Status: 200 OK
- Body: Successful response data

**Error Response**
- Status: 404 Not Found
- Body: Error message

**Edge Case**
- Status: 400 Bad Request
- Body: Validation error

## Mock Server Behavior

### Default Behavior
- Returns first example by default
- Matches request method and URL
- Returns 404 if no match found

### Example Matching
Mock servers match requests based on:
- HTTP method (GET, POST, etc.)
- URL path
- Query parameters (optional)
- Request headers (optional)
- Request body (optional)

### Advanced Matching
Use examples with specific criteria:
- Different status codes
- Different response bodies
- Conditional responses based on headers

## Using Mock Servers

### Basic Usage
Replace your real API URL with mock URL:
```
Real: https://api.example.com/users
Mock: https://abc123.mock.pstmn.io/users
```

### With Environment Variables
1. Create environment variable `base_url`
2. Set value to mock URL for development
3. Set value to real URL for production
4. Use `{{base_url}}/users` in requests

### Switching Between Mock and Real
```
Development: {{base_url}} = https://abc123.mock.pstmn.io
Production: {{base_url}} = https://api.example.com
```

## Mock Server Features

### Dynamic Responses
Use variables in examples:
```json
{
  "id": {{$randomInt}},
  "name": "{{$randomFirstName}}",
  "email": "{{$randomEmail}}",
  "timestamp": {{$timestamp}}
}
```

### Conditional Responses
Create multiple examples with different conditions:
- Example 1: Status 200 (valid request)
- Example 2: Status 400 (invalid request)
- Example 3: Status 401 (unauthorized)

### Response Headers
Add custom headers in examples:
```
X-Custom-Header: CustomValue
X-Rate-Limit: 100
```

### Response Delay
Simulate network latency:
- Not directly configurable in Postman
- Can be simulated with pre-request scripts

## Best Practices

### Design
- Create realistic mock responses
- Include all expected fields
- Use proper data types
- Match real API structure

### Organization
- Group related mock endpoints
- Use descriptive example names
- Document each example
- Keep examples up to date

### Testing
- Test with mock server first
- Verify frontend works independently
- Test edge cases
- Test error scenarios

### Collaboration
- Share mock server with team
- Use for API contract testing
- Document expected responses
- Get feedback from stakeholders

## Use Cases

### Frontend Development
- Develop UI without backend
- Test user flows
- Verify data handling
- Visual debugging

### API Prototyping
- Share API design with team
- Get early feedback
- Iterate on API structure
- Validate requirements

### Parallel Development
- Frontend and backend work simultaneously
- Agree on API contract
- Implement independently
- Integrate later

### Testing
- Test error handling
- Test edge cases
- Test loading states
- Test offline scenarios

### Documentation
- Provide working examples
- Show response formats
- Demonstrate API usage
- Interactive API exploration

## Advanced Mocking

### JSON Schema Validation
Define response structure:
```json
{
  "type": "object",
  "properties": {
    "id": {"type": "number"},
    "name": {"type": "string"},
    "email": {"type": "string"}
  },
  "required": ["id", "name", "email"]
}
```

### Random Data Generation
Use built-in variables:
```
{{$timestamp}}
{{$randomInt}}
{{$randomFirstName}}
{{$randomLastName}}
{{$randomEmail}}
{{$randomPhoneNumber}}
{{$randomCity}}
{{$randomCountry}}
{{$randomCompanyName}}
```

### Custom Logic with Pre-request Scripts
```javascript
// Generate dynamic response based on request
const requestId = pm.request.url.path.join("/");
if (requestId === "users/1") {
  pm.environment.set("response_type", "success");
} else {
  pm.environment.set("response_type", "error");
}
```

## Managing Mock Servers

### View Mock Servers
1. Click "Mock Servers" in sidebar
2. See all your mock servers
3. View mock server details

### Edit Mock Server
1. Click on mock server
2. Edit settings
3. Add/remove examples
4. Save changes

### Delete Mock Server
1. Click on mock server
2. Click "Delete"
3. Confirm deletion

### Share Mock Server
1. Click on mock server
2. Click "Share"
3. Invite team members
4. Set permissions

## Mock Server Analytics

### View Analytics
1. Click on mock server
2. View usage statistics
3. See request counts
4. Monitor performance

### Metrics Available
- Total requests
- Requests by endpoint
- Response time
- Error rate

## Practice Exercise

1. Create a mock server from your collection
2. Add example responses for:
   - Successful GET request (200)
   - Not found error (404)
   - Validation error (400)
3. Use dynamic variables in responses
4. Test the mock server with requests
5. Switch between mock and real URLs using environment variables
6. Share the mock server URL with your team

## Tips

- Use descriptive example names
- Keep mock responses realistic
- Document each example's purpose
- Use environment variables for easy switching
- Test frontend with mock server before backend is ready
- Keep mock server in sync with API changes
- Use mock servers for API contract testing
- Monitor mock server usage and performance

---
*Last updated: April 2026*
