# Creating and Managing Collections

## What are Collections?

Collections are groups of saved API requests that can be organized and shared. They help you:
- Organize related requests together
- Share APIs with your team
- Run requests in sequence
- Document your API
- Automate testing

## Creating a Collection

### Method 1: From Sidebar
1. Click "Collections" in the left sidebar
2. Click "New Collection" (or the `+` icon)
3. Enter collection details:
   - **Name**: Descriptive name (e.g., "User API", "Product Service")
   - **Description**: What this collection contains
4. Click "Create"

### Method 2: While Saving a Request
1. Create and send a request
2. Click "Save" next to the request
3. Select "Create new collection"
4. Enter collection name
5. Save the request

## Collection Structure

### Folders within Collections
Organize requests into folders for better structure:

1. Right-click on collection name
2. Select "Add Folder"
3. Enter folder name (e.g., "Authentication", "Users", "Products")
4. Drag and drop requests into folders

### Example Structure
```
User API Collection
├── Authentication
│   ├── Login
│   ├── Register
│   └── Refresh Token
├── Users
│   ├── Get All Users
│   ├── Get User by ID
│   ├── Create User
│   ├── Update User
│   └── Delete User
└── Profile
    ├── Get Profile
    └── Update Profile
```

## Adding Requests to Collections

### Save Existing Request
1. Open the request
2. Click "Save"
3. Select the collection/folder
4. Enter request name
5. Add description (optional)
6. Save

### Create Request Directly in Collection
1. Right-click on collection or folder
2. Select "Add Request"
3. Enter request name
4. Configure the request
5. Save

## Collection Settings

### Access Collection Settings
1. Click on collection name in sidebar
2. Click the "..." (three dots) menu
3. Select "Edit"

### Key Settings

**Authorization**
- Set default auth type for all requests in collection
- Options: API Key, Bearer Token, Basic Auth, OAuth 2.0, etc.
- Individual requests can override this

**Pre-request Scripts**
- Scripts that run before every request in the collection
- Useful for setting headers, variables, authentication tokens

**Tests**
- Scripts that run after every request
- Used for validation and automation

**Variables**
- Define collection-level variables
- Accessible in all requests within the collection

## Running Collections

### Run Entire Collection
1. Click on collection name
2. Click "Run collection" (or the play icon)
3. Configure run options:
   - Environment selection
   - Number of iterations
   - Delay between requests
4. Click "Run Collection"

### Collection Runner Features
- Run requests in sequence
- View detailed results for each request
- Export test results
- Run with different data sets (CSV/JSON)

### Run Individual Folder
1. Right-click on a folder
2. Select "Run folder"
3. Configure and run

## Importing and Exporting Collections

### Export Collection
1. Right-click on collection
2. Select "Export"
3. Choose format:
   - Collection v2.1 (recommended)
   - Collection v2.0
4. Save the JSON file

### Import Collection
1. Click "Import" in the top-left
2. Select the JSON file
3. Review import settings
4. Click "Import"

## Sharing Collections

### Share with Team
1. Right-click on collection
2. Select "Share"
3. Choose sharing method:
   - Invite team members
   - Create shareable link
   - Publish to workspace

### Publish as API Documentation
1. Right-click on collection
2. Select "Publish documentation"
3. Add description and details
4. Publish to make it publicly accessible

## Best Practices

### Naming Conventions
- Use clear, descriptive names
- Be consistent (e.g., "Get Users", "Create User")
- Use action verbs (Get, Create, Update, Delete)

### Organization
- Group related requests in folders
- Use logical hierarchy
- Keep collections focused on one API or service

### Documentation
- Add descriptions to collections and folders
- Document each request with examples
- Include expected responses and error cases

### Version Control
- Export collections regularly
- Use meaningful version names
- Keep backups of important collections

## Collection Variables

### Define Variables
1. Go to collection settings
2. Click "Variables" tab
3. Add variables:
   - **Variable name**: e.g., `base_url`
   - **Initial value**: e.g., `https://api.example.com`
   - **Current value**: Can differ from initial

### Use Variables in Requests
Reference variables with double braces:
```
{{base_url}}/users
{{api_key}}
{{user_id}}
```

### Variable Scopes (Priority Order)
1. Global variables (lowest priority)
2. Environment variables
3. Collection variables
4. Local variables (highest priority)

## Advanced Features

### Request Chaining
Use data from one request in subsequent requests:
```javascript
// Test script to extract data
const jsonData = pm.response.json();
pm.environment.set("user_id", jsonData.id);
```

### Collection-Level Scripts
Run scripts for entire collection:
- **Pre-request**: Before each request
- **Tests**: After each request

### Mock Servers
Create mock servers from collections:
1. Right-click collection
2. Select "Mock server"
3. Configure mock settings
4. Get mock URL for testing

## Practice Exercise

Create a collection for JSONPlaceholder API:

1. Create collection named "JSONPlaceholder API"
2. Create folders: "Posts", "Users", "Comments"
3. Add these requests:
   - **Posts folder**:
     - GET all posts
     - GET single post
     - POST new post
   - **Users folder**:
     - GET all users
     - GET single user
   - **Comments folder**:
     - GET comments for post
4. Run the collection
5. Export the collection

## Tips

- Use collections to document your API workflow
- Run collections as regression tests
- Share collections with team for onboarding
- Use collection variables for easy configuration changes
- Keep collections organized as they grow

---
*Last updated: April 2026*
