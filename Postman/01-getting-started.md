# Getting Started with Postman

## What is Postman?

Postman is a popular API development platform that makes it easy to:
- Create, share, test, and document APIs
- Design and debug APIs
- Automate testing
- Monitor API performance
- Collaborate with team members

## Installation

### Download Postman
1. Visit https://www.postman.com/downloads/
2. Download the version for your OS (Windows, Mac, or Linux)
3. Install the application
4. Sign up for a Postman account (free tier available)

### Alternative: Use Postman in Browser
- You can also use Postman directly in your web browser at https://web.postman.com/
- Requires account creation

## Postman Interface Overview

### Main Components

1. **Sidebar (Left)**
   - Collections - Organize related API requests
   - APIs - View and manage API definitions
   - Environments - Manage variables for different environments
   - History - View all sent requests
   - Mock Servers - Create mock API responses

2. **Request Builder (Center)**
   - Method selector (GET, POST, PUT, DELETE, etc.)
   - URL input field
   - Tabs: Params, Authorization, Headers, Body, Pre-request Script, Tests, Settings

3. **Response Viewer (Right/Bottom)**
   - Response body
   - Status code and time
   - Headers
   - Cookies
   - Test results

## Your First API Request

### Step 1: Create a Simple GET Request

1. Click "New" button or press `Cmd/Ctrl + N`
2. Select "HTTP Request"
3. Enter a name for your request (e.g., "Get Users")
4. Choose a collection or create a new one
5. In the request builder:
   - Select method: `GET`
   - Enter URL: `https://jsonplaceholder.typicode.com/users`
6. Click "Send"

### Step 2: View the Response

- Response will appear in the right panel
- Status: `200 OK`
- Response time: ~XXX ms
- Response size: ~XX KB
- Body: JSON array of user data

## Key Concepts

### HTTP Methods
- **GET** - Retrieve data
- **POST** - Create new data
- **PUT** - Update entire data
- **PATCH** - Partial update
- **DELETE** - Remove data

### Request URL Structure
```
https://api.example.com/v1/users/123
```
- Protocol: `https://`
- Domain: `api.example.com`
- Path: `/v1/users/123`

### Query Parameters
- Added after `?` in URL
- Multiple parameters separated by `&`
- Example: `https://api.example.com/users?page=1&limit=10`

## Saving Your Work

### Save a Request
1. Click "Save" button next to the request
2. Enter request name
3. Select or create a collection
4. Add description (optional)

### Create a Collection
1. Click "Collections" in sidebar
2. Click "New Collection"
3. Enter collection name
4. Add description
5. Save

## Tips for Beginners

- Start with public APIs like JSONPlaceholder for practice
- Use descriptive names for requests and collections
- Save frequently used requests to collections
- Explore the History tab to find previous requests
- Use keyboard shortcuts (Cmd/Ctrl + N for new request)

## Next Steps

After mastering the basics:
- Learn to create and manage collections
- Understand environment variables
- Write tests for your requests
- Explore pre-request scripts
- Learn about authentication methods

## Practice Exercise

Try these requests to practice:

1. **GET all posts**: `https://jsonplaceholder.typicode.com/posts`
2. **GET specific post**: `https://jsonplaceholder.typicode.com/posts/1`
3. **GET comments for post**: `https://jsonplaceholder.typicode.com/posts/1/comments`
4. **GET user by ID**: `https://jsonplaceholder.typicode.com/users/1`

---
*Last updated: April 2026*
