# API Documentation

The FINAL_PROJECT_MCJOLIBOT API provides a RESTful interface for managing helpdesk tickets, users, and authentication. This documentation provides details about available endpoints, request/response formats, and authentication requirements.

## Base URL

```
https://localhost:5001
```

## Authentication

The API uses JWT (JSON Web Token) authentication. Include the token in the Authorization header:

```
Authorization: Bearer <your_token>
```

### Authentication Endpoints

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
    "username": "string",
    "password": "string"
}
```

Response:
```json
{
    "token": "string",
    "expiration": "datetime",
    "user": {
        "id": "string",
        "username": "string",
        "email": "string",
        "role": "string"
    }
}
```

## Ticket Management

### Get All Tickets
```http
GET /api/tickets
Authorization: Bearer <token>
```

Response:
```json
[
    {
        "id": "string",
        "title": "string",
        "description": "string",
        "status": "string",
        "priority": "string",
        "createdAt": "datetime",
        "updatedAt": "datetime",
        "assignedTo": "string",
        "createdBy": "string"
    }
]
```

### Create Ticket
```http
POST /api/tickets
Authorization: Bearer <token>
Content-Type: application/json

{
    "title": "string",
    "description": "string",
    "priority": "string"
}
```

### Update Ticket
```http
PUT /api/tickets/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
    "title": "string",
    "description": "string",
    "status": "string",
    "priority": "string"
}
```

### Get Ticket by ID
```http
GET /api/tickets/{id}
Authorization: Bearer <token>
```

## User Management

### Get All Users
```http
GET /api/users
Authorization: Bearer <token>
```

### Create User
```http
POST /api/users
Authorization: Bearer <token>
Content-Type: application/json

{
    "username": "string",
    "email": "string",
    "password": "string",
    "role": "string"
}
```

### Update User
```http
PUT /api/users/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
    "email": "string",
    "role": "string"
}
```

## Remarks

### Add Remark to Ticket
```http
POST /api/tickets/{ticketId}/remarks
Authorization: Bearer <token>
Content-Type: application/json

{
    "content": "string"
}
```

### Get Ticket Remarks
```http
GET /api/tickets/{ticketId}/remarks
Authorization: Bearer <token>
```

## Error Responses

The API uses standard HTTP status codes and returns error details in the following format:

```json
{
    "statusCode": "number",
    "message": "string",
    "details": "string"
}
```

Common status codes:
- 200: Success
- 201: Created
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 500: Internal Server Error

## Rate Limiting

The API implements rate limiting to prevent abuse. Current limits:
- 100 requests per minute per IP
- 1000 requests per hour per user

## Swagger Documentation

Interactive API documentation is available at:
```
https://localhost:5001/swagger
```

## Best Practices

1. Always include the Authorization header with valid JWT token
2. Use appropriate HTTP methods for operations
3. Validate request data before sending
4. Implement proper error handling for all API calls
