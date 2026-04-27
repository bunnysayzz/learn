# API Documentation

## What is API Documentation?

API documentation in Postman allows you to:
- Create interactive API documentation
- Share API specifications with team
- Provide examples and usage guides
- Document request/response formats
- Generate beautiful documentation automatically
- Keep docs in sync with your collection

## Creating Documentation

### Publish Collection as Documentation
1. Right-click on collection
2. Select "Publish documentation"
3. Add documentation details:
   - **Collection name**
   - **Description**
   - **Version**
   - **Base URL**
4. Click "Publish"

### Documentation Features
- Auto-generated from collection
- Interactive request examples
- Response examples
- Parameter descriptions
- Authentication details
- Code snippets in multiple languages

## Adding Documentation to Requests

### Request Description
1. Open a request
2. Click on the request name
3. Add description in the text area
4. Use Markdown for formatting

### Example Request Description
```markdown
## Get User by ID

Retrieves a single user by their unique ID.

### Parameters
- `id` (path, required): The user's unique identifier

### Response
Returns a user object with the following fields:
- `id`: User ID
- `name`: Full name
- `email`: Email address
- `phone`: Phone number

### Example
```
GET /users/1
```

### Errors
- `404`: User not found
```

### Folder Description
1. Right-click on folder
2. Select "Edit"
3. Add description
4. Save

### Collection Description
1. Right-click on collection
2. Select "Edit"
3. Add description
4. Save

## Markdown in Documentation

### Headers
```markdown
# Heading 1
## Heading 2
### Heading 3
```

### Text Formatting
```markdown
**Bold text**
*Italic text*
~~Strikethrough~~
`Inline code`
```

### Lists
```markdown
- Item 1
- Item 2
  - Nested item

1. Numbered item
2. Another item
```

### Links
```markdown
[Link text](https://example.com)
```

### Code Blocks
```markdown
```
GET /users
```

```json
{
  "name": "John"
}
```
```

### Tables
```markdown
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | number | Yes | User ID |
| name | string | No | User name |
```

### Blockquotes
```markdown
> Important note
```

## Documenting Parameters

### Query Parameters
Add description in Params tab:
1. Click "Params" tab
2. Add parameter
3. Click on the parameter row
4. Add description
5. Enable/disable required checkbox

### Path Parameters
Document in request description:
```markdown
### Path Parameters
- `userId` (required): The ID of the user to retrieve
```

### Headers
Document in request description:
```markdown
### Headers
- `Authorization`: Bearer token (required)
- `Content-Type`: application/json
```

### Request Body
Document in request description:
```markdown
### Request Body
```json
{
  "name": "string (required)",
  "email": "string (required, must be valid email)",
  "age": "number (optional, minimum 18)"
}
```
```

## Documenting Responses

### Save Example Responses
1. Send a request
2. Click "Save Response"
3. Name the example (e.g., "Success", "Error")
4. Add description
5. Save

### Multiple Response Examples
- Save different scenarios (success, error, edge cases)
- Name examples descriptively
- Add descriptions for each

### Example Response Description
```markdown
### Success Response (200 OK)
Returns the user object when found.

### Error Response (404 Not Found)
Returns when user ID doesn't exist.
```

## Documenting Authentication

### In Collection Description
```markdown
## Authentication

This API uses Bearer token authentication.

### Getting a Token
Send a POST request to `/auth/login` with credentials:
```json
{
  "username": "your_username",
  "password": "your_password"
}
```

### Using the Token
Include the token in the Authorization header:
```
Authorization: Bearer <your_token>
```
```

### In Request Description
```markdown
### Authentication
This endpoint requires authentication. Include a valid Bearer token in the Authorization header.
```

## Publishing Documentation

### Public Documentation
1. Right-click collection
2. Select "Publish documentation"
3. Choose visibility: "Public"
4. Add details and publish
5. Share the generated URL

### Private Documentation
1. Right-click collection
2. Select "Publish documentation"
3. Choose visibility: "Private"
4. Only accessible to team members

### Team Workspace
1. Move collection to team workspace
2. Publish documentation
3. Automatically shared with team

## Postman API Network

### Publish to API Network
1. Right-click collection
2. Select "Publish to API Network"
3. Add API details:
   - API name
   - Category
   - Description
   - Website URL
4. Submit for review

### Benefits
- Discoverable by other developers
- Increases API visibility
- Community feedback
- Professional presentation

## Best Practices

### Documentation Structure
- Start with overview and getting started
- Group related endpoints
- Provide clear examples
- Document all parameters
- Include error responses

### Writing Style
- Use clear, concise language
- Be consistent with terminology
- Use active voice
- Avoid jargon when possible
- Include code examples

### Examples
- Provide working examples
- Show both request and response
- Include common use cases
- Document edge cases
- Show error scenarios

### Maintenance
- Keep docs in sync with API changes
- Update examples regularly
- Review documentation periodically
- Get feedback from users
- Version your documentation

### Accessibility
- Use clear headings
- Provide code snippets
- Include visual aids when helpful
- Make it searchable
- Link related topics

## Documentation Templates

### Endpoint Template
```markdown
## Endpoint Name

Brief description of what this endpoint does.

### HTTP Method
`GET` / `POST` / `PUT` / `PATCH` / `DELETE`

### URL
```
https://api.example.com/v1/resource
```

### Authentication
Required / Not required

### Parameters

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| param1 | string | Yes | Description |

#### Path Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | number | Yes | Resource ID |

### Request Body
```json
{
  "field1": "value1",
  "field2": "value2"
}
```

### Response
```json
{
  "id": 1,
  "field1": "value1"
}
```

### Status Codes
- `200 OK`: Success
- `400 Bad Request`: Invalid input
- `401 Unauthorized`: Authentication required
- `404 Not Found`: Resource not found

### Example
```bash
curl -X GET https://api.example.com/v1/resource/1 \
  -H "Authorization: Bearer <token>"
```
```

### Collection Template
```markdown
# API Name

Brief description of the API.

## Base URL
```
https://api.example.com/v1
```

## Authentication
Describe authentication method and how to obtain credentials.

## Rate Limiting
Describe rate limits and how to handle them.

## Common Headers
List common headers used across the API.

## Common Error Codes
List common error codes and their meanings.

## Endpoints
- [Endpoint 1](#endpoint-1)
- [Endpoint 2](#endpoint-2)

---

## Getting Started
Quick start guide for new users.

## Changelog
Version history and changes.
```

## Practice Exercise

1. Add descriptions to your collection
2. Add descriptions to each folder
3. Add descriptions to each request
4. Save example responses for different scenarios
5. Document authentication requirements
6. Publish your collection as documentation
7. Share the documentation URL

## Tips

- Use Markdown for rich formatting
- Save multiple response examples
- Document all parameters and their types
- Include authentication details
- Provide code examples in multiple languages
- Keep documentation updated with API changes
- Use consistent formatting throughout
- Include error scenarios and their handling

---
*Last updated: April 2026*
