# FINAL_PROJECT_MCJOLIBOT

## Overview
Welcome to the FINAL_PROJECT_MCJOLIBOT wiki! This wiki serves as the central documentation hub for our project, providing comprehensive information about the project structure, setup, and usage.

## Table of Contents
1. [Project Overview](#project-overview)
2. [Getting Started](#getting-started)
3. [Project Structure](#project-structure)
4. [Features](#features)
5. [Contributing](#contributing)
6. [Documentation](#documentation)

## Project Overview
FINAL_PROJECT_MCJOLIBOT is a comprehensive Helpdesk Management System built with ASP.NET Core and modern web technologies. The system provides a robust platform for managing support tickets, user authentication, and team collaboration. It features a secure API backend with JWT authentication and a modern frontend interface for seamless user experience.

## Getting Started
To get started with the project:

1. Clone the repository
2. Install dependencies:
   - .NET 6.0 SDK or later
   - SQL Server (or use in-memory repositories for local)
   - Node.js and npm (for frontend development)
3. Configure the environment:
   - Set up database connection in `appsettings.json`
   - Configure JWT settings
4. Run the application:
   - Backend: `dotnet run`
   - Frontend: Navigate to `frontend` directory and run `npm start`


## Project Structure
The project follows a clean architecture pattern:

```
FINAL_PROJECT_MCJOLIBOT/
├── Controllers/           # API Controllers
├── Models/               # Data models and DTOs
├── Services/             # Business logic services
├── Repositories/         # Data access layer
├── Interfaces/           # Interface definitions
├── Data/                 # Database context and configurations
├── frontend/            # Frontend application
├── Properties/          # Project properties
├── Program.cs           # Application entry point
├── appsettings.json     # Application configuration
```

## Features
- **Secure Authentication**: JWT-based authentication system with role-based access control
- **Ticket Management**: Create, update, and track support tickets with full history
- **User Management**: Comprehensive user management with different roles and permissions
- **API Documentation**: Swagger/OpenAPI integration for easy API exploration
- **Database Support**: Flexible database options with both SQL Server and in-memory repositories
- **Audit Trail**: Comprehensive audit logging for all system actions
- **CORS Support**: Secure cross-origin resource sharing configuration
- **HTTPS Support**: Built-in HTTPS redirection for secure communication

## Contributing
We welcome contributions!

## Documentation
- [API Documentation](API-Documentation) - Complete API reference with Swagger UI
- [User Guide](User-Guide) - End-user documentation
- [Developer Guide](Developer-Guide) - Technical documentation for developers
- [Setup Guide](Setup-Guide) - Detailed setup and configuration instructions

---

--- This wiki is a living document and will be updated as the project evolves. If you find any issues or have suggestions for improvement, please open an issue or submit a pull request.---