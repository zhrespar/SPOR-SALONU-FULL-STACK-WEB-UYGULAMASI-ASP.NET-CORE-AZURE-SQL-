# Gym Management System

### Full-Stack Web Application | ASP.NET Core MVC & Azure SQL

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C Sharp](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge)
![EF Core](https://img.shields.io/badge/Entity_Framework-Core-512BD4?style=for-the-badge)
![Azure SQL](https://img.shields.io/badge/Azure-SQL_Database-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVC-2563EB?style=for-the-badge)

## Overview

Gym Management System is a full-stack web application developed using ASP.NET Core MVC (.NET 8), Entity Framework Core, and Azure SQL Database.

The application centralizes gym operations by managing members, membership packages, courses, and member-course participation records through a relational database and a web-based interface.

The project demonstrates practical application of object-oriented programming, MVC architecture, object-relational mapping, relational database design, and cloud database integration.

## Project at a Glance

| Application scope | Implementation |
|:---|:---|
| Core management domains | 4 |
| Membership package types | 5 |
| Relational database tables | 4 |
| Backend framework | ASP.NET Core MVC (.NET 8) |
| Cloud database | Azure SQL Database |

## Core Features

| Module | Functionality |
|:---|:---|
| Member Management | Create, read, update, and delete member records |
| Membership Management | Manage daily, monthly, quarterly, semiannual, and annual packages |
| Course Management | Manage gym course records |
| Participation Tracking | Associate members with courses and track participation |
| Relational Data Management | Maintain relationships through primary and foreign keys |
| Cloud Integration | Store and access application data using Azure SQL Database |

## System Architecture

```mermaid
flowchart TD
    U[Web Browser] --> V[Presentation Layer: Bootstrap / MVC Views]
    V --> C[Application Layer: MVC Controllers]
    C --> M[Domain Models]
    C --> E[Entity Framework Core / LINQ]
    M --> E
    E --> D[(Azure SQL Database)]
    classDef web fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef app fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    classDef db fill:#dcfce7,stroke:#16a34a,color:#14532d
    class U,V web
    class C,M,E app
    class D db
```

### Architecture Responsibilities

| Layer | Responsibility |
|:---|:---|
| View | Present data and collect user input |
| Controller | Handle requests and coordinate application operations |
| Model | Represent application entities and domain data |
| Entity Framework Core | Map .NET entities to relational database records |
| Azure SQL Database | Persist and retrieve relational data |

## Database Design

The system uses four relational tables. Original Turkish table names are preserved below.

### Entity-Relationship Diagram

```mermaid
erDiagram
    UyelikPaketi ||--o{ Uye : assigns
    Uye ||--o{ Katilim : has
    Ders ||--o{ Katilim : includes
```

| Entity | English equivalent | Purpose |
|:---|:---|:---|
| `UyelikPaketi` | Membership Package | Membership package information |
| `Uye` | Member | Gym member records |
| `Ders` | Course | Course information |
| `Katilim` | Participation | Member-course associations |

### Relational Design Principles

- Primary keys identify individual records.
- Foreign keys establish relationships between entities.
- One membership package can be associated with multiple members.
- Members and courses have a many-to-many relationship represented by the participation table.
- Normalization reduces redundant data, while foreign key constraints support referential integrity.

The diagram represents the logical relationships rather than the complete physical SQL schema.

## Membership Packages

| Package | Duration |
|:---|:---|
| Daily | 1 day |
| Monthly | 1 month |
| Quarterly | 3 months |
| Semiannual | 6 months |
| Annual | 12 months |

## Member Management Workflow

```mermaid
flowchart LR
    A[Member Management] --> B{CRUD Operation}
    B --> C[Create]
    B --> D[Read]
    B --> E[Update]
    B --> F[Delete]
    C --> G[EF Core]
    D --> G
    E --> G
    F --> G
    G --> H[(Azure SQL)]
```

## Cloud Database Integration

The application uses Microsoft Azure SQL Database as its cloud-based relational data store. Entity Framework Core provides the data access layer, allowing database operations to be expressed through C# entities and LINQ queries.

```mermaid
flowchart LR
    A[ASP.NET Core MVC] --> B[Entity Framework Core]
    B --> C[SQL Connection]
    C --> D[(Azure SQL Database)]
```

Cloud database integration separates application logic from database infrastructure and demonstrates how a .NET application can work with a managed relational database service.

## Technology Stack

| Category | Technologies |
|:---|:---|
| Programming Language | C# |
| Backend | ASP.NET Core MVC (.NET 8) |
| Frontend | Bootstrap |
| ORM | Entity Framework Core |
| Database | SQL Server / Azure SQL Database |
| Query Technology | LINQ |
| Architecture | Model–View–Controller (MVC) |
| Cloud Platform | Microsoft Azure |

## Getting Started

### Prerequisites

- .NET 8 SDK
- Azure SQL Database access or a compatible SQL Server environment
- A suitable .NET development environment

### Local Setup

Clone or download the repository, open the directory containing the application project, and restore its dependencies:

```bash
dotnet restore
dotnet build
dotnet run
```

Configure the database connection using the connection-string key expected by the application. Ensure the database schema is available before running database-dependent operations. Follow the application console output for the local URL.

> These are standard .NET setup commands. Exact project paths, connection-string keys, and database initialization steps depend on the repository configuration.

### Configuration and Security

Do not commit database passwords or production connection strings to GitHub. Use environment variables, .NET User Secrets for local development, or a suitable secret-management service. These are recommended practices, not claims about the current implementation.

## Engineering Concepts Demonstrated

- Full-stack web application development
- Object-oriented programming with C#
- Separation of concerns using MVC
- CRUD operations and data persistence
- Object-relational mapping with Entity Framework Core
- Relational database modeling and normalization
- Primary and foreign key constraints
- LINQ-based data access
- Cloud database connectivity

## Future Enhancements

Potential extensions include:

- Authentication and role-based authorization
- Membership expiration tracking and notifications
- Course scheduling and capacity management
- Administrative analytics and reporting dashboards
- Automated testing and CI/CD pipelines
- Containerization and cloud application deployment

These are proposed improvements, not currently verified features.

---

**Gym Management System** — A full-stack .NET application demonstrating relational data management and cloud database integration.
