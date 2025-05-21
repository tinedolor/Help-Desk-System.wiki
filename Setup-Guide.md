# Setup Guide

This guide will help you set up and run the FINAL_PROJECT_MCJOLIBOT project on your local machine.

## Prerequisites

- .NET 6.0 SDK or later
- SQL Server (or use in-memory repositories for development)
- Node.js and npm (for frontend development)
- Git
- Visual Studio 2022 or Visual Studio Code (recommended)

## Backend Setup

1. **Clone the Repository**
   ```bash
   git clone [https://github.com/tinedolor/FINAL_PROJECT_MCJOLIBOT]
   cd FINAL_PROJECT_MCJOLIBOT
   ```

2. **Configure Database**
   - Open `appsettings.json`
   - Update the connection string:
   ```json
   "ConnectionStrings": {
     "DefaultConnection": "Server=your_server;Database=HelpdeskDb;Trusted_Connection=True;"
   }
   ```

3. **Configure JWT Settings**
   - In `appsettings.json`, update the JWT settings:
   ```json
   "Jwt": {
     "Key": "your-secret-key-here",
     "Issuer": "your-issuer",
     "Audience": "your-audience"
   }
   ```

4. **Run the Backend**
   ```bash
   dotnet run
   ```
   The API will be available at `https://localhost:5001`

## Frontend Setup

1. **After Cloning the repository**
   ```bash
   cd frontend
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Configure Environment**
   - Create a `.env` file in the frontend directory
   - Add the following:
   ```
   REACT_APP_API_URL=https://localhost:5001
   ```

4. **Run the Frontend**
   ```bash
   npm start
   ```
   The frontend will be available at `http://localhost:3000`

## Development Options

### Using In-Memory Repositories
For development without a database:
1. Set `"UseInMemoryRepositories": true` in `appsettings.json`
2. The application will use in-memory repositories for users and remarks

### Using SQL Server
For production or testing with a real database:
1. Set `"UseInMemoryRepositories": false` in `appsettings.json`
2. Ensure your SQL Server connection string is properly configured

## Troubleshooting

### Common Issues

1. **Database Connection Issues**
   - Verify SQL Server is running
   - Check connection string in `appsettings.json`
   - Ensure database exists and migrations are applied

2. **JWT Authentication Issues**
   - Verify JWT settings in `appsettings.json`
   - Check token expiration time
   - Ensure proper CORS configuration

3. **Frontend Connection Issues**
   - Verify API URL in frontend `.env` file
   - Check CORS configuration in backend
   - Ensure both frontend and backend are running

For additional help, please open an issue in the repository.