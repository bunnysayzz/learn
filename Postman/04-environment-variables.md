# Environment Variables and Globals

## What are Variables?

Variables in Postman allow you to store and reuse values across requests. They help you:
- Avoid hardcoding values
- Switch between environments (dev, staging, production)
- Share configuration with team
- Maintain sensitive data securely
- Make requests dynamic and reusable

## Variable Scopes

Postman has different variable scopes with specific priority:

### Priority Order (Highest to Lowest)
1. **Local Variables** - Request-specific, highest priority
2. **Data Variables** - From CSV/JSON files (Collection Runner)
3. **Environment Variables** - Environment-specific
4. **Collection Variables** - Collection-wide
5. **Global Variables** - Available everywhere, lowest priority

### Scope Details

**Global Variables**
- Available in all requests across all collections
- Used for values that never change
- Example: API version, common URLs

**Collection Variables**
- Available within a specific collection
- Used for collection-specific configuration
- Example: Base URL for a specific API

**Environment Variables**
- Specific to an environment (dev, staging, prod)
- Switch between environments easily
- Example: API keys, base URLs, authentication tokens

**Local Variables**
- Temporary, only for current request
- Set in scripts or manually
- Cleared after request completes

**Data Variables**
- From external data files (CSV/JSON)
- Used in Collection Runner for data-driven testing
- Example: Test with multiple user accounts

## Creating Environments

### Create a New Environment
1. Click "Environments" in the left sidebar
2. Click "New Environment" (or the `+` icon)
3. Enter environment name (e.g., "Development", "Staging", "Production")
4. Add variables:
   - **Variable name**: e.g., `base_url`
   - **Initial value**: e.g., `https://dev.api.example.com`
   - **Current value**: Can differ from initial
5. Click "Save"

### Switching Environments
1. Click the environment dropdown in the top-right
2. Select the desired environment
3. All requests now use that environment's variables

### Example Environments

**Development Environment**
```
base_url: https://dev.api.example.com
api_key: dev_key_12345
timeout: 5000
```

**Staging Environment**
```
base_url: https://staging.api.example.com
api_key: staging_key_67890
timeout: 3000
```

**Production Environment**
```
base_url: https://api.example.com
api_key: prod_key_abcde
timeout: 1000
```

## Using Variables in Requests

### Syntax
Reference variables with double braces:
```
{{variable_name}}
```

### In URLs
```
{{base_url}}/users
{{base_url}}/posts/{{post_id}}
```

### In Headers
```
Authorization: Bearer {{access_token}}
X-API-Key: {{api_key}}
```

### In Request Body
```json
{
  "username": "{{username}}",
  "email": "{{email}}",
  "apiKey": "{{api_key}}"
}
```

### In Scripts
```javascript
// Get variable value
const baseUrl = pm.environment.get("base_url");
const apiKey = pm.globals.get("api_key");

// Set variable value
pm.environment.set("user_id", 123);
pm.globals.set("timestamp", Date.now());
```

## Managing Variables

### Add Variable
1. Go to environment or collection settings
2. Click "Variables" tab
3. Click "Add Variable"
4. Enter name and value
5. Save

### Edit Variable
1. Click on the variable in the list
2. Modify the value
3. Changes reflect immediately

### Delete Variable
1. Click the variable
2. Click "Delete" or trash icon

### Variable Persistence
- **Initial value**: Default value, persists
- **Current value**: Temporary, resets to initial on restart
- Use "Persist All" to save current values as initial

## Global Variables

### Create Global Variables
1. Click the eye icon (quick look) in the top-right
2. Click "Globals" tab
3. Add variables
4. Save

### When to Use Globals
- Values used across all collections
- API version numbers
- Common configuration
- Utility functions

### Example Globals
```
api_version: v1
default_timeout: 5000
date_format: YYYY-MM-DD
```

## Collection Variables

### Create Collection Variables
1. Right-click on collection
2. Select "Edit"
3. Click "Variables" tab
4. Add variables
5. Save

### When to Use Collection Variables
- Collection-specific base URLs
- Authentication details for specific API
- Collection-wide configuration

### Example Collection Variables
```
base_url: https://api.github.com
auth_token: {{github_token}}
per_page: 100
```

## Environment Variables

### Best Practices
- Never commit sensitive data to version control
- Use different environments for different stages
- Keep production secrets secure
- Document variable names and purposes

### Common Environment Variables
```
base_url: API base URL
api_key: Authentication key
auth_token: OAuth/JWT token
username: Test username
password: Test password
database_url: Database connection string
```

## Working with Variables in Scripts

### Get Variable Values
```javascript
// Get from different scopes
const globalVar = pm.globals.get("variable_name");
const envVar = pm.environment.get("variable_name");
const collectionVar = pm.collectionVariables.get("variable_name");

// Get variable (automatically checks all scopes)
const value = pm.variables.get("variable_name");
```

### Set Variable Values
```javascript
// Set in different scopes
pm.globals.set("variable_name", "value");
pm.environment.set("variable_name", "value");
pm.collectionVariables.set("variable_name", "value");
pm.variables.set("variable_name", "value"); // Local
```

### Clear Variables
```javascript
// Clear specific variable
pm.environment.unset("variable_name");
pm.globals.unset("variable_name");

// Clear all variables in scope
pm.environment.clear();
pm.globals.clear();
```

## Dynamic Variables

Postman provides built-in dynamic variables:

### Timestamp Variables
```
{{$timestamp}} - Current timestamp (Unix)
{{$randomInt}} - Random integer between 0-1000
{{$randomFirstName}} - Random first name
{{$randomLastName}} - Random last name
{{$randomEmail}} - Random email address
{{$randomPhoneNumber}} - Random phone number
{{$randomCity}} - Random city name
{{$randomCountry}} - Random country
```

### Usage
```
{{$timestamp}}
{{$randomEmail}}
{{$randomInt}}
```

### Example Use Cases
- Generate unique data for testing
- Create random user profiles
- Generate timestamps for requests
- Test with varied inputs

## Variable Examples

### Example 1: Base URL Configuration
**Environment: Development**
```
base_url: https://dev.api.example.com
```

**Request URL:**
```
{{base_url}}/users
```

**Actual URL sent:**
```
https://dev.api.example.com/users
```

### Example 2: Authentication Token
**Pre-request Script:**
```javascript
// Get token from login response
const token = pm.environment.get("access_token");
pm.request.headers.add({
  key: "Authorization",
  value: `Bearer ${token}`
});
```

### Example 3: Dynamic User ID
**Test Script:**
```javascript
// Extract user_id from response
const response = pm.response.json();
pm.environment.set("user_id", response.id);
```

**Next Request:**
```
{{base_url}}/users/{{user_id}}
```

### Example 4: Data-Driven Testing
**CSV File (test_data.csv):**
```
username,password,email
user1,pass123,user1@test.com
user2,pass456,user2@test.com
user3,pass789,user3@test.com
```

**Request Body:**
```json
{
  "username": "{{username}}",
  "password": "{{password}}",
  "email": "{{email}}"
}
```

## Security Best Practices

### Sensitive Data
- Never hardcode API keys, passwords, or tokens
- Use environment variables for secrets
- Don't commit environment files to version control
- Use Postman's "Secrets" feature for sensitive data

### Environment Management
- Use separate environments for each stage
- Limit access to production environment
- Rotate credentials regularly
- Audit variable usage

### Sharing
- Share environments with team carefully
- Use variable descriptions for clarity
- Document required variables for new team members

## Practice Exercise

1. Create three environments: Development, Staging, Production
2. Add these variables to each:
   - `base_url` (different for each environment)
   - `api_key` (different for each environment)
   - `timeout` (different for each environment)
3. Create a request using `{{base_url}}/users`
4. Switch between environments and verify the URL changes
5. Create a global variable for `api_version`
6. Use it in your request headers

## Tips

- Use descriptive variable names
- Document what each variable does
- Use consistent naming conventions
- Test with different environments
- Keep variable names short but meaningful
- Use variable descriptions for team collaboration

---
*Last updated: April 2026*
