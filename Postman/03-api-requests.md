# Writing API Requests (GET, POST, PUT, DELETE)

## HTTP Methods Overview

| Method | Purpose | Idempotent | Safe |
|--------|---------|------------|------|
| GET | Retrieve data | Yes | Yes |
| POST | Create new data | No | No |
| PUT | Update/replace entire data | Yes | No |
| PATCH | Partial update | No | No |
| DELETE | Remove data | Yes | No |

## GET Requests

### Purpose
Retrieve data from the server without modifying anything.

### Basic GET Request
1. Select method: `GET`
2. Enter URL: `https://jsonplaceholder.typicode.com/users`
3. Click "Send"

### GET with Query Parameters
Add parameters in the "Params" tab or directly in URL:

**Method 1: Using Params Tab**
1. Click "Params" tab
2. Add key-value pairs:
   - Key: `page`, Value: `1`
   - Key: `limit`, Value: `10`
3. URL automatically updates to: `https://api.example.com/users?page=1&limit=10`

**Method 2: Direct in URL**
```
https://api.example.com/users?page=1&limit=10
```

### GET with Path Parameters
Include variable parts in the URL path:
```
https://api.example.com/users/123
```
Where `123` is the user ID.

### GET Examples

**Get all users**
```
GET https://jsonplaceholder.typicode.com/users
```

**Get specific user**
```
GET https://jsonplaceholder.typicode.com/users/1
```

**Get with filters**
```
GET https://jsonplaceholder.typicode.com/posts?userId=1
```

## POST Requests

### Purpose
Create new data on the server.

### Basic POST Request
1. Select method: `POST`
2. Enter URL: `https://jsonplaceholder.typicode.com/posts`
3. Go to "Body" tab
4. Select "raw" and "JSON" from dropdown
5. Add JSON body:
```json
{
  "title": "My Post",
  "body": "This is the post content",
  "userId": 1
}
```
6. Click "Send"

### POST with Form Data
Use "x-www-form-urlencoded" or "form-data" for form submissions:

**x-www-form-urlencoded**
1. Select "Body" tab
2. Choose "x-www-form-urlencoded"
3. Add key-value pairs

**form-data** (for file uploads)
1. Select "Body" tab
2. Choose "form-data"
3. Add key-value pairs
4. For files, change type from "Text" to "File"

### POST Examples

**Create a new post**
```json
POST https://jsonplaceholder.typicode.com/posts
Body:
{
  "title": "My New Post",
  "body": "Post content here",
  "userId": 1
}
```

**Create a user**
```json
POST https://jsonplaceholder.typicode.com/users
Body:
{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "555-1234"
}
```

## PUT Requests

### Purpose
Update/replace an entire resource. All fields must be provided.

### Basic PUT Request
1. Select method: `PUT`
2. Enter URL with resource ID: `https://jsonplaceholder.typicode.com/posts/1`
3. Go to "Body" tab
4. Select "raw" and "JSON"
5. Add complete JSON with all fields:
```json
{
  "id": 1,
  "title": "Updated Title",
  "body": "Updated body content",
  "userId": 1
}
```
6. Click "Send"

### PUT vs POST
- **PUT**: Updates existing resource (requires ID)
- **POST**: Creates new resource (no ID needed)

### PUT Example

**Update entire post**
```json
PUT https://jsonplaceholder.typicode.com/posts/1
Body:
{
  "id": 1,
  "title": "Updated Post Title",
  "body": "This is the updated content",
  "userId": 1
}
```

## PATCH Requests

### Purpose
Partial update of a resource. Only send fields you want to change.

### Basic PATCH Request
1. Select method: `PATCH`
2. Enter URL with resource ID: `https://jsonplaceholder.typicode.com/posts/1`
3. Go to "Body" tab
4. Select "raw" and "JSON"
5. Add only fields to update:
```json
{
  "title": "New Title Only"
}
```
6. Click "Send"

### PATCH vs PUT
- **PUT**: Replaces entire resource (all fields required)
- **PATCH**: Updates specific fields (only changed fields sent)

### PATCH Example

**Update only title**
```json
PATCH https://jsonplaceholder.typicode.com/posts/1
Body:
{
  "title": "Updated Title Only"
}
```

## DELETE Requests

### Purpose
Remove a resource from the server.

### Basic DELETE Request
1. Select method: `DELETE`
2. Enter URL with resource ID: `https://jsonplaceholder.typicode.com/posts/1`
3. Click "Send"
4. Response typically: `200 OK` or `204 No Content`

### DELETE Example

**Delete a post**
```
DELETE https://jsonplaceholder.typicode.com/posts/1
```

**Delete a user**
```
DELETE https://jsonplaceholder.typicode.com/users/1
```

## Request Headers

### What are Headers?
Metadata about the request (authentication, content type, etc.)

### Common Headers

**Content-Type**
Specifies the format of the request body:
- `application/json` - JSON data
- `application/xml` - XML data
- `application/x-www-form-urlencoded` - Form data
- `multipart/form-data` - File uploads

**Authorization**
Authentication credentials:
- `Bearer <token>` - JWT tokens
- `Basic <credentials>` - Base64 encoded
- `ApiKey <key>` - API key

**Accept**
Tells server what response format you want:
- `application/json`
- `application/xml`

### Adding Headers in Postman
1. Click "Headers" tab
2. Add key-value pairs
3. Postman auto-adds common headers like Content-Type

### Example Headers
```
Content-Type: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Accept: application/json
User-Agent: PostmanRuntime/7.29.0
```

## Request Body Types

### raw
Send raw data in various formats:
- JSON
- XML
- HTML
- Text

### x-www-form-urlencoded
Standard form encoding (URL-encoded key-value pairs)

### form-data
For multipart requests (file uploads, complex forms)

### binary
For sending binary data (images, files)

### GraphQL
For GraphQL queries and mutations

## Authentication in Requests

### API Key
1. Go to "Authorization" tab
2. Select "API Key" from dropdown
3. Add key and value
4. Choose where to add (Header or Query Params)

### Bearer Token
1. Go to "Authorization" tab
2. Select "Bearer Token"
3. Enter token value

### Basic Auth
1. Go to "Authorization" tab
2. Select "Basic Auth"
3. Enter username and password

### OAuth 2.0
1. Go to "Authorization" tab
2. Select "OAuth 2.0"
3. Configure with client ID, secret, etc.
4. Click "Get New Access Token"

## Status Codes

### Success Codes
- `200 OK` - Request succeeded
- `201 Created` - Resource created (POST)
- `204 No Content` - Success but no body (DELETE)

### Redirect Codes
- `301 Moved Permanently` - Permanent redirect
- `302 Found` - Temporary redirect

### Client Error Codes
- `400 Bad Request` - Invalid request
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource doesn't exist
- `409 Conflict` - Conflict with current state

### Server Error Codes
- `500 Internal Server Error` - Server error
- `502 Bad Gateway` - Invalid response from upstream
- `503 Service Unavailable` - Server temporarily down

## Best Practices

### Request Design
- Use appropriate HTTP methods
- Use plural nouns for resource names (`/users` not `/user`)
- Use kebab-case for URLs (`/user-profiles` not `/userProfiles`)
- Keep URLs logical and hierarchical

### Body Formatting
- Always set correct Content-Type header
- Validate JSON syntax before sending
- Use proper data types (strings, numbers, booleans)

### Error Handling
- Check status codes
- Read error messages in response body
- Handle authentication errors properly

### Testing
- Test with valid data
- Test with invalid data
- Test edge cases
- Verify response structure

## Practice Exercise

Create requests for a simple blog API:

1. **GET** all posts: `https://jsonplaceholder.typicode.com/posts`
2. **GET** single post: `https://jsonplaceholder.typicode.com/posts/1`
3. **POST** new post with body
4. **PUT** update post 1 with complete data
5. **PATCH** update only title of post 1
6. **DELETE** post 1

Save all requests in a collection with folders for each method.

## Tips

- Use Postman's code generation to see requests in different languages
- Save frequently used headers in collection settings
- Use environment variables for base URLs and authentication
- Test with both valid and invalid data
- Document expected responses for each request

---
*Last updated: April 2026*
