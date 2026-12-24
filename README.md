# MiniWebApp

MiniWebApp is the first ASP.NET Core Razor Pages application in this repository. It is a small, complete web app for user registration and sign-in, backed by PostgreSQL and cookie authentication.

## Project role

The project shows how a typical .NET web flow is put together:

1. The user opens pages in the browser.
2. Razor Pages handle the forms (register, login, logout).
3. Entity Framework Core reads and writes users in PostgreSQL.
4. Cookie authentication remembers the signed-in user and protects the Dashboard.

This is a learning project covering pages, models, the database, password hashing, and protected routes. It is not meant for production: there are no roles, password reset, or admin panel.

## What the app does

- **Home** (`/`) — public landing page.
- **Register** (`/Register`) — creates an account with username, first name, last name, and password.
- **Login** (`/Login`) — checks username and password, then sets a cookie session.
- **Dashboard** (`/Dashboard`) — visible only after sign-in; shows the username and full name.
- **Logout** (`/Logout`) — clears the session and returns to the home page.
- **Privacy** (`/Privacy`) — static page from the template.

Passwords are **not stored in readable form**. `PasswordHasher` creates a PBKDF2-SHA256 hash with a random salt (100,000 iterations). The database stores a record in the form `salt;hash`.

## Technologies

| Part | Choice |
| --- | --- |
| Runtime | .NET 10 |
| UI | ASP.NET Core Razor Pages + Bootstrap |
| ORM | Entity Framework Core |
| Database | PostgreSQL 16 (Docker) |
| Auth | Cookie authentication |
| Secrets | User Secrets for the connection string; `.env` for Docker |

## Structure

```
MiniWebApp/
├── Pages/                 # Razor pages and PageModel classes
│   ├── Index.cshtml
│   ├── Register.cshtml
│   ├── Login.cshtml
│   ├── Logout.cshtml
│   ├── Dashboard.cshtml   # [Authorize]
│   └── Shared/_Layout.cshtml
├── Models/User.cs         # user entity
├── Data/AppDbContext.cs   # EF Core context
├── Services/PasswordHasher.cs
├── Migrations/            # Users table schema
├── Program.cs             # services, auth, pipeline
├── docker-compose.yml     # PostgreSQL container
├── .env.example           # sample Docker variables
└── MiniWebApp.csproj
```

Data flow:

```
Browser → Razor Page → AppDbContext → PostgreSQL
                 ↓
         Cookie (sign-in / sign-out)
```

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for PostgreSQL)
- EF Core CLI (once): `dotnet tool install --global dotnet-ef`

## Running the app

### 1. Database in Docker

Copy the sample environment file and set a password:

```powershell
Copy-Item .env.example .env
```

In `.env`, replace `POSTGRES_PASSWORD` with your own password. Then start the database:

```powershell
docker compose up -d
```

PostgreSQL listens on `localhost:5433` (the port from `.env`).

### 2. Connection string

The app reads `ConnectionStrings:DefaultConnection`. The password must match `POSTGRES_PASSWORD` in `.env`:

```powershell
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=localhost;Port=5433;Database=miniwebapp;Username=miniwebapp;Password=YOUR_PASSWORD"
```

### 3. Migrations

```powershell
dotnet ef database update
```

This creates the `Users` table.

### 4. Application

```powershell
dotnet run
```

Open `https://localhost:7202` or `http://localhost:5019`.

## How to use it

1. Open **Register** and create an account (username 3–50 characters, password at least 6).
2. Open **Login** and sign in.
3. **Dashboard** is available. Without sign-in, the app redirects you to Login.
4. **Logout** in the navigation ends the session.

The cookie session lasts 8 hours and is extended while the user is active (`SlidingExpiration`).

## User model

`Users` table:

| Column | Description |
| --- | --- |
| `Id` | primary key |
| `Username` | unique sign-in name (checked at registration) |
| `PasswordHash` | PBKDF2 hash, not the original password |
| `FirstName` | first name |
| `LastName` | last name |
| `RegisteredAt` | registration time (UTC) |

## Security notes for local work

- Do not commit `.env` or User Secrets.
- Do not put the connection string in `appsettings.json`.
- This is a local demo: HTTPS redirect and cookie auth are enabled, but there is no rate limiting, lockout after failed passwords, or email confirmation.

## Status

Learning / first Razor project. The basic flow of registration, sign-in, and a protected page is implemented.
