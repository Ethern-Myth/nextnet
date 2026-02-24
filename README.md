# Next NET

## Full Stack Microservices Application

------------------------------------------------------------------------

## 1. Project Summary

This project demonstrates a full-stack microservices architecture
using:

-   Frontend: Next.js (App Router) + TailwindCSS + shadcn/ui
-   Backend: .NET 10 Web API
-   Database: PostgreSQL
-   Messaging: RabbitMQ
-   Containerization: Docker & Docker Compose

The solution implements:

-   User Registration
-   Secure Login (JWT Authentication)
-   Protected Dashboard Route
-   PostgreSQL persistence using Entity Framework Core
-   RabbitMQ event publishing
-   Fully containerized environment

------------------------------------------------------------------------

## Screenshots

![Screenshot](screenshots/nextnet1.png)

![Screenshot](screenshots/nextnet2.png)

------------------------------------------------------------------------

## 2. Architecture Overview

The system follows a lightweight microservice pattern:

Frontend (Next.js) -> Backend API (.NET 10) -> PostgreSQL (Data
Persistence) -> RabbitMQ (Event Messaging)

Each service runs independently in Docker.

------------------------------------------------------------------------

## 3. How Authentication Works

1.  User registers
2.  Password is hashed and stored in PostgreSQL
3.  Backend publishes a "UserRegistered" event to RabbitMQ
4.  User logs in
5.  Credentials are validated
6.  JWT token is generated
7.  Frontend stores JWT in localStorage
8.  Protected routes verify token before granting access

If authentication fails, an error message is displayed.

------------------------------------------------------------------------

## 4. Protected Routes

Frontend protection: - JWT stored in localStorage - AuthContext checks
authentication state - Dashboard route redirects unauthenticated users
to Login

Backend protection: - JWT middleware validates Authorization header -
Unauthorized requests return 401

------------------------------------------------------------------------

## 5. Running the Application

## Option A: Docker (Recommended)

From project root:

``` bash
docker compose up -d --build
```

Access:

Frontend: http://localhost:3000

Backend API: http://localhost:5000

RabbitMQ Management UI: http://localhost:15672

Default RabbitMQ credentials: - Username: guest - Password: guest

------------------------------------------------------------------------

## Option B: Run Services Manually

Backend:

``` bash
cd backend
dotnet restore
dotnet run
```

Frontend:

``` bash
cd frontend
npm install
npm run dev
```

------------------------------------------------------------------------

## 6. Build Script

The project includes a build script for convenience:

Windows:

``` powershell
./build.ps1
```

Linux / macOS:

``` bash
./build.sh
```

Both scripts execute:

``` bash
docker compose up -d --build
```

------------------------------------------------------------------------

## 7. Microservice Component (RabbitMQ)

RabbitMQ is used to demonstrate service decoupling.

Events published: - UserRegistered - UserLoggedIn

This allows future expansion such as: - Email notification service -
Logging service - Analytics service

The architecture supports horizontal scalability and clean service
separation.

------------------------------------------------------------------------

## 8. Database

-   PostgreSQL container
-   Persistent Docker volume
-   Managed via Entity Framework Core migrations

------------------------------------------------------------------------

## 9. Design Decisions

-   JWT chosen for stateless authentication
-   Docker ensures reproducible environment
-   RabbitMQ demonstrates event-driven architecture
-   EF Core used for ORM and migrations
-   Clear separation of concerns between services

------------------------------------------------------------------------

## 10. Conclusion

This project demonstrates:

-   Secure authentication
-   Route protection
-   Database integration
-   Message broker integration
-   Containerized microservice architecture
-   Clean, extensible system design

The solution is production-structured and easily extendable.

------------------------------------------------------------------------

## Source code

Find the source code here:

[https://gitlab.com/Ethern-Myth/reactnet-project#](https://gitlab.com/Ethern-Myth/reactnet-project#)

------------------------------------------------------------------------

## License

Created by Ethern Myth and licensed under MIT
