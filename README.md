# Deadline Tracker (C#)

A console app for tracking module assignments and due dates.
Built as a hands-on way to learn C# and .NET.

## Status
**Phase 2 complete:** data stored in SQL Server with EF Core (v0.2-efcore).
Next: Phase 3, restructuring the code into layers and adding tests.

## Features
- Add assignments with a title, module code and due date
- List assignments sorted by due date, with overdue ones flagged
- Mark assignments as done
- Delete assignments
- Show assignments due in the next 7 days
- Data is saved in SQL Server, so it survives closing the program.

## Roadmap
- [x] Phase 1: Console app, in-memory (classes, enums, LINQ)
- [x] Phase 2: SQL Server + Entity Framework Core

## What I'm learning
See [docs/learning-log.md](docs/learning-log.md).

## Running locally
**Requirements:** .NET 10 SDK and a SQL Server instance (e.g. SQL Server Express)

1. Clone the repo
2. Open `AppDbContext.cs` and change the server name in the connection string
   to match your SQL Server instance
3. Install the EF Core tool (once): `dotnet tool install --global dotnet-ef`
4. In the project folder, create the database: `dotnet ef database update`
5. Run the app: `dotnet run`

