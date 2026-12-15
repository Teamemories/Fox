# 00. Introduction

- What is Foxtail?
- Key Features
- Supported Database Engines
- Requirements & Dependencies
- Installation (NuGet)
- Basic Concepts

## What is Foxtail?

Foxtail is a .NET database library written in C# that provides a unified API for working with relational databases.

It abstracts database-specific operations behind a provider-based architecture, allowing applications to interact with supported database engines through a consistent interface.

Foxtail currently supports SQL Server and SQLite.

The library provides database connection management, database and table operations, data manipulation, transactions, and provider-specific functionality.

Its primary goal is to simplify database operations while preserving access to database-specific capabilities when necessary.

## Key Features

- **Multiple Database Providers:** Supports SQL Server and SQLite through a unified API.
- **Connection Management:** Creates database connections using strongly typed configuration.
- **Database Operations:** Supports database creation, modification, deletion, and database selection.
- **Table Operations:** Provides APIs for creating, modifying, and deleting tables.
- **Data Operations:** Supports inserting, updating, deleting, and retrieving records.
- **Transactions:** Provides asynchronous transactions, commit, rollback, and savepoints.
- **Entity Framework Core Integration:** Supports EF Core configuration and entity configurations.
- **Dapper Integration:** Includes Dapper as a project dependency for database operations.
- **Provider Capabilities:** Identifies supported operations for each database provider.
- **Asynchronous Execution:** Supports asynchronous operations and cancellation tokens.
- **Operation Results:** Provides structured operation results and execution status.
- **Resource Management:** Manages database connections and transaction resources.

Feature availability may depend on the selected database provider.

## Supported Database Engines

Foxtail currently supports the following database engines:

| Database Engine      | Provider          |  Status   |
| -------------------- | ----------------- | :-------: |
| Microsoft SQL Server | SqlServerProvider | Supported |
| SQLite               | SqliteProvider    | Supported |

Each provider implements database-specific behavior, including:

- Connection configuration.
- Database selection.
- Entity Framework Core integration.
- Identifier quoting.
- Table existence detection.
- Trigger generation.
- Provider capability reporting.

Not all operations are available on every provider.

For example, SQL Server and SQLite have different capabilities and SQL syntax. Foxtail handles these differences through its provider architecture.

## Requirements & Dependencies

### Requirements

| Requirement              |    Version    |
| :----------------------- | :-----------: |
| .NET SDK                 |     11.0      |
| Target Framework         |    net11.0    |
| Language                 |      C#       |
| Nullable Reference Types |    Enabled    |
| Implicit Usings          |    Enabled    |
| Output Type              | Class Library |

### Dependencies

Foxtail currently uses the following NuGet packages:

| Package                                 | Purpose                              |
| :-------------------------------------- | :----------------------------------- |
| Dapper                                  | Database query and execution support |
| Microsoft.Data.SqlClient                | SQL Server connectivity              |
| Microsoft.Data.Sqlite                   | SQLite connectivity                  |
| Microsoft.EntityFrameworkCore           | Entity Framework Core integration    |
| Microsoft.EntityFrameworkCore.Sqlite    | SQLite EF Core provider              |
| Microsoft.EntityFrameworkCore.SqlServer | SQL Server EF Core provider          |
| Microsoft.Bcl.Cryptography              | Cryptography support                 |

The package versions are defined in the Foxtail project file.

## Installation (NuGet)

If Foxtail is available through NuGet, install it using:

```bash
dotnet add package Foxtail
```

Alternatively, use the Package Manager Console:

```powershell
Install-Package Foxtail
```

To reference Foxtail directly from its source project:

```bash
dotnet add reference ../Foxtail/Foxtail.csproj
```

The project targets .NET 11, so the consuming application must use a compatible .NET environment.

## Basic Concepts

Understanding the following concepts makes working with Foxtail easier.

### 1. Database Configuration

`ConnectionConfigure` defines the connection settings required to connect to a database.

It identifies the database engine and contains the relevant connection parameters.

Example:

```csharp
using Foxtail.Connection;

var config = new ConnectionConfigure
{
    Engine = ConnectionEngine.SQLite,
    DataSource = "application.db"
};
```

For SQL Server:

```csharp
var config = new ConnectionConfigure
{
    Engine = ConnectionEngine.SqlServer,
    ServerAddress = "localhost",
    DatabaseName = "ApplicationDb",
    IntegratedSecurity = true
};
```

### 2. Database Instance

`Database` represents the main entry point for database operations.

Create an instance using `Database.Imagine()`:

```csharp
using Foxtail.Core;

var database = Database.Imagine(config);
```

This method builds the connection string, initializes the internal operation context, and prepares the appropriate database resources.

### 3. Database Selection

A database can be selected using `Use()`:

```csharp
var selectedDatabase = database.Use("ApplicationDb");
```

This returns a database instance bound to the selected database.

The original instance remains unchanged.

### 4. Database and Table Targets

Foxtail provides target objects for performing database and table operations.

`DatabaseTarget` represents operations against a selected database.

`TableTarget<T>` represents operations against a table associated with an entity type.

These targets provide access to the relevant operation methods.

### 5. Database Providers

Providers handle database-specific implementation details.

Foxtail currently includes:

- `SqlServerProvider`
- `SqliteProvider`

The provider architecture allows the public API to remain consistent while SQL generation and database-specific behavior are handled internally.

### 6. Database Options

`DatabaseOptions` provides additional configuration for database operations.

It supports registering Entity Framework Core entity configurations individually or from an assembly.

Example:

```csharp
var options = new DatabaseOptions();

options.Configure(new UserConfiguration());
```

Assembly-based configuration is also available:

```csharp
options.ConfigureFromAssembly(
    typeof(UserConfiguration).Assembly
);
```

Options can be supplied when creating a database instance:

```csharp
var database = Database.Imagine(config, options);
```

### 7. Transactions

Foxtail provides an asynchronous transaction API.

Transactions support:

- Starting transactions.
- Committing changes.
- Rolling back changes.
- Configuring isolation levels.
- Creating savepoints.

Transactions must be disposed after use.

### 8. Provider Capabilities

Not every database engine supports every operation.

Foxtail uses provider capabilities to represent these differences.

For example, SQL Server currently advertises support for:

- Backup.
- Stored procedures.
- Triggers.
- Parallel writes.
- Forced database deletion.

SQLite currently advertises trigger support.

Always consider provider capabilities before using provider-specific operations.

---

# 01. Connection Management

1. Creating a Database Connection
2. Connecting to SQL Server
3. Connecting to SQLite
4. SQL Server Authentication
5. Windows Authentication
6. Connection Configuration
7. DatabaseOptions
8. Entity Framework Configurations
9. Selecting a Database with Use()

Foxtail uses `ConnectionConfigure` to define database connection settings. The configuration is passed to `Database.Imagine()` to create a `Database` instance.

## 1.1 Connection Engines

Foxtail currently supports two database engines:

- `ConnectionEngine.SqlServer`
- `ConnectionEngine.SQLite`

```csharp
using Foxtail.Connection;

var engine = ConnectionEngine.SqlServer;
```

The selected engine determines which connection string builder and database connection implementation Foxtail uses.

## 1.2 Connection Configuration

`ConnectionConfigure` is a record containing the settings required to configure a database connection.

### SQL Server Configuration

```csharp
var config = new ConnectionConfigure
{
    Engine = ConnectionEngine.SqlServer,
    ServerAddress = "localhost",
    ServerPort = 1433,
    DatabaseName = "MyDatabase",

    IntegratedSecurity = false,
    Username = "sa",
    Password = "your-password"
};
```

Important properties:

|          Property          | Description                                                                 |
| :------------------------: | :-------------------------------------------------------------------------- |
|          `Engine`          | Database engine. Required.                                                  |
|      `ServerAddress`       | SQL Server address.                                                         |
|        `ServerPort`        | Optional SQL Server port.                                                   |
|        `DataSource`        | Alternative server address when `ServerAddress` is empty.                   |
|       `DatabaseName`       | Initial database name.                                                      |
|    `IntegratedSecurity`    | Enables integrated authentication.                                          |
|         `Username`         | SQL Server username when integrated security is disabled.                   |
|         `Password`         | SQL Server password.                                                        |
|        `Encryption`        | Enables connection encryption.                                              |
|  `TrustServerCertificate`  | Controls whether the server certificate is trusted without validation.      |
|         `Pooling`          | Enables connection pooling.                                                 |
| `MultipleActiveResultSets` | Enables Multiple Active Result Sets (MARS).                                 |
|   `PersistSecurityInfo`    | Controls whether security information is retained in the connection string. |
|      `CommandTimeout`      | SQL Server connection-string command timeout setting.                       |
|     `ApplicationName`      | Application name supplied to SQL Server.                                    |

If both `ServerAddress` and `DataSource` are provided, `ServerAddress` takes precedence.

When `IntegratedSecurity` is `false`, `Username` must be provided.

### SQLite Configuration

```csharp
var config = new ConnectionConfigure
{
    Engine = ConnectionEngine.SQLite,
    DataSource = "data/app.db"
};
```

For SQLite, `DataSource` specifies the database file or data source.

The current SQLite connection builder uses `DataSource` to construct the connection string. The other SQL Server-specific configuration properties are not applied by this builder.

## 1.3 Creating a Database Instance

Use `Database.Imagine()` to create a database instance:

```csharp
using Foxtail.Connection;
using Foxtail.Core;

var config = new ConnectionConfigure
{
    Engine = ConnectionEngine.SqlServer,
    ServerAddress = "localhost",
    DatabaseName = "MyDatabase",
    IntegratedSecurity = true
};

Database database = Database.Imagine(config);
```

An optional `DatabaseOptions` instance can be passed as the second argument:

```csharp
var database = Database.Imagine(config, options);
```

`Imagine()` builds the connection string and initializes the internal operation context. It does not expose a connection object directly.

## 1.4 Selecting a Database

A `Database` instance can be created with an initial database name through `ConnectionConfigure.DatabaseName`.

Alternatively, use `Use()` to create an instance bound to another database:

```csharp
var database = Database.Imagine(config);

var anotherDatabase = database.Use("AnotherDatabase");
```

`Use()` returns a new `Database` instance when the requested name differs from the current binding. The original instance remains unchanged.

To check the current binding:

```csharp
bool isBound = database.IsBound;
string? databaseName = database.DatabaseName;
```

- `IsBound` indicates whether a database name is selected.
- `DatabaseName` returns the selected name, or `null` when the instance is not bound.

For SQLite, the initial binding is derived from `DataSource`. For SQL Server, it is derived from `DatabaseName`.

## 1.5 Database Target

Use `Target()` to obtain a `DatabaseTarget` for the currently selected database:

```csharp
var target = database.Target();
```

A specific database name can also be supplied:

```csharp
var target = database.Target("AnotherDatabase");
```

If the instance has no selected database and no name is passed to `Target()`, Foxtail throws an `InvalidOperationException`.

## 1.6 Connection Configuration Validation

Foxtail validates several settings while building the connection string.

**SQL Server:**
- A server address or data source must be provided.
- The port must be between `0` and `65535`, if specified.
- The command timeout cannot be negative.
- A username is required when integrated security is disabled.

**SQLite:**
- `DataSource` must not be null, empty, or whitespace.

Invalid configuration values cause an exception during connection-string construction.

## 1.7 Important Notes

- `ConnectionConfigure` is immutable after initialization because its properties use `init`.
- A `Database` instance represents a configured database context; it is not itself a permanently open connection.
- `Use()` creates a database-bound instance without modifying the original instance.
- Connection creation is handled internally by Foxtail.

**Next:** 02. Database & Table Operations

---

# 02. Database Structure Operations

1. Creating a Database
2. Modifying a Database
3. Deleting a Database
4. Creating a Table
5. Modifying a Table
6. Deleting a Table
7. Working with Schema Changes
8. Provider Capabilities

# 03. Data Operations

1. Inserting Data
2. Updating Data
3. Updating Data with Conditions
4. Updating Multiple Records
5. Deleting Data
6. Deleting Data with Conditions
7. Deleting Multiple Records
8. Extracting Data
9. Batch Operations

# 04. Specialized Operations

1. Database Backup
2. Table Backup
3. Executing Stored Procedures
4. Streaming Stored Procedure Results
5. Working with Triggers

# 05. Transactions

1. Starting a Transaction
2. Committing a Transaction
3. Rolling Back a Transaction
4. Transaction Isolation Levels
5. Savepoints
6. Transaction Best Practices

# 06. Execution & Results

1. Understanding OperationResult
2. Operation Status
3. Handling Errors
4. Operation Events
5. CancellationToken
6. Async Operations
7. Execution Strategies

# 07. Advanced Usage

1. Working with Multiple Databases
2. Working with Multiple Providers
3. Resource Management
4. Parallel Operations
5. Performance Considerations
6. Best Practices
