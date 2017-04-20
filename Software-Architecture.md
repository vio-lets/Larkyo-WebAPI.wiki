# Software Architecture

## Project Structure

### Current Projects

* Larkyo.Infrastructure - Contains interfaces or abstract classes only which is dictates the layering, and modularization of the project.
* Larkyo.EF - Contains concrete implementations provided by the Entity Framework
* Larkyo.WebAPI - Contains the REST interface to access the underlying database.

### Potential Projects

* Larkyo.ADO - Contains concrete implementations provided by the ADO.NET framework (For scenarios where tight integration with the database through straight SQL is required.)
* Larkyo.Core - Contains concrete implementations that is not data access specific.