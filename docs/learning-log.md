# Learning Log

## Phase 1: Console app (26 Nov 2026)

- During phase 1 of building, I learned TryParse, which is essentially a method that converts a string into an integer and stores the converted value on the out parameter.
- I learned about namespaces in C#; I learned that they are no different from packages in Java where you keep classes with related functionalities together.
- I also learned about the methods, OrderBy, Where and FirstOrDefault which come in handy when I want to organize the output in a specific manner.

- **TryParse:** converts text into another type (int, DateTime) without
  crashing if the text is invalid. It returns "true" or "false" and passes the
  converted value back through the "out" parameter.
- **Namespaces:** work like Java packages. They group related classes together.
- **LINQ methods:** "OrderBy" sorts stuff, "Where" filters, and "FirstOrDefault"
  finds the first match (or null). These allow me to shape the output without hassle.

### What confused me
- **TryParseExact:** Still am not entirely comfortable with the parameters of this method. Will look into it in-depth.

## Phase 2: SQL Server + EF Core (29 Nov 2026)

- A DbContext is like Java Persistent API's EntityManager or session. It holds the connection and keeps track of changes to objects.
- DbSet<T> is like a JpaRepository<T>: an access point to a single table. (eg., DbSet<T> becomes a single table, and each public property becomes a column.)
- Migration is a script describing a change to the databas structure.
- "migrations add" generates a script from my classes.
- "database update" runs the script against SQL Server creating the database, table and columns.
- **I learned this is important because when i later add a property to a class, I create a new migration and the existing table is changed with its data kept instead of deleting and recreating the database.**
- I also learned the significance of saveChanges() that when i perform CRUD operations the changes are only recorded in-memory and nothing reaches the database until saveChanges() is called.

### What confused me
- I had difficulty initially understanding what migration is, and its significance.
