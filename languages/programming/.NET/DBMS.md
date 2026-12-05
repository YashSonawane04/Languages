# Entity Framework Core Cheatsheet

> **Note:** The framework is called **Entity Framework Core** (EF Core), Microsoft's ORM (Object-Relational Mapper) for .NET. It maps C# classes to database tables so you can work with data using C# objects instead of raw SQL.

## Table of Contents

- [1. Core Concepts](#1-core-concepts)
- [2. Installation and Setup](#2-installation-and-setup)
  - [2.1 NuGet Packages per Database](#21-nuget-packages-per-database)
  - [2.2 Install the EF CLI Tool](#22-install-the-ef-cli-tool)
- [3. Entities and DbContext](#3-entities-and-dbcontext)
- [4. Data Annotations](#4-data-annotations)
  - [4.1 Common Annotations](#41-common-annotations)
  - [4.2 Example Entity](#42-example-entity)
- [5. Fluent API](#5-fluent-api)
- [6. Relationships](#6-relationships)
  - [6.1 One-to-Many](#61-one-to-many)
  - [6.2 One-to-One](#62-one-to-one)
  - [6.3 Many-to-Many](#63-many-to-many)
- [7. Connecting to Databases](#7-connecting-to-databases)
  - [7.1 Connection Strings Overview](#71-connection-strings-overview)
  - [7.2 SQL Server](#72-sql-server)
  - [7.3 PostgreSQL](#73-postgresql)
  - [7.4 MySQL / MariaDB](#74-mysql--mariadb)
  - [7.5 SQLite](#75-sqlite)
  - [7.6 Oracle](#76-oracle)
  - [7.7 In-Memory (Testing)](#77-in-memory-testing)
  - [7.8 Storing Connection Strings Safely](#78-storing-connection-strings-safely)
- [8. Running Databases in Docker](#8-running-databases-in-docker)
  - [8.1 Docker Run Commands](#81-docker-run-commands)
  - [8.2 Docker Compose (Multiple Databases)](#82-docker-compose-multiple-databases)
  - [8.3 Connecting Your App to the Container](#83-connecting-your-app-to-the-container)
  - [8.4 App and DB Both in Docker](#84-app-and-db-both-in-docker)
- [9. Migrations](#9-migrations)
- [10. CRUD Operations](#10-crud-operations)
- [11. Querying](#11-querying)
  - [11.1 LINQ Queries](#111-linq-queries)
  - [11.2 Loading Related Data](#112-loading-related-data)
  - [11.3 Raw SQL](#113-raw-sql)
- [12. Performance Tips](#12-performance-tips)
- [13. Troubleshooting](#13-troubleshooting)

---

## 1. Core Concepts

| Concept | Description |
|---------|-------------|
| **Entity** | A C# class that maps to a database table |
| **DbContext** | Session with the database; manages connections, queries, and change tracking |
| **DbSet&lt;T&gt;** | Represents a table; used to query and save entities |
| **Migration** | Versioned C# file describing a schema change |
| **Change Tracker** | Detects modifications to entities so `SaveChanges()` knows what SQL to generate |
| **Provider** | Database-specific plugin (SQL Server, PostgreSQL, etc.) |
| **Code-First** | Define classes first, generate the database from them |
| **Database-First** | Generate classes from an existing database (scaffolding) |

---

## 2. Installation and Setup

### 2.1 NuGet Packages per Database

Every project needs `Microsoft.EntityFrameworkCore.Design` (for migrations) plus **one** provider package.

| Database | Provider Package |
|----------|------------------|
| SQL Server | `Microsoft.EntityFrameworkCore.SqlServer` |
| PostgreSQL | `Npgsql.EntityFrameworkCore.PostgreSQL` |
| MySQL / MariaDB | `Pomelo.EntityFrameworkCore.MySql` |
| SQLite | `Microsoft.EntityFrameworkCore.Sqlite` |
| Oracle | `Oracle.EntityFrameworkCore` |
| MongoDB | `MongoDB.EntityFrameworkCore` |
| In-Memory (tests) | `Microsoft.EntityFrameworkCore.InMemory` |

```bash
# Always needed
dotnet add package Microsoft.EntityFrameworkCore.Design

# Pick your provider (example: SQL Server)
dotnet add package Microsoft.EntityFrameworkCore.SqlServer

# Or PostgreSQL
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL

# Or MySQL
dotnet add package Pomelo.EntityFrameworkCore.MySql

# Or SQLite
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

### 2.2 Install the EF CLI Tool

```bash
dotnet tool install --global dotnet-ef
dotnet tool update --global dotnet-ef   # update later
dotnet ef --version                      # verify
```

---

## 3. Entities and DbContext

```csharp
// Models/Product.cs
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
}
```

```csharp
// Data/AppDbContext.cs
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options) { }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Category> Categories => Set<Category>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Fluent API configuration goes here
        base.OnModelCreating(modelBuilder);
    }
}
```

Register it in `Program.cs` (see [Section 7](#7-connecting-to-databases) for each provider):

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));
```

---

## 4. Data Annotations

Annotations are attributes placed on entity classes/properties. They live in:

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
```

### 4.1 Common Annotations

| Attribute | Applies To | Purpose |
|-----------|-----------|---------|
| `[Key]` | Property | Marks primary key |
| `[Required]` | Property | Column is `NOT NULL` |
| `[MaxLength(100)]` | Property | Max string/array length |
| `[MinLength(3)]` | Property | Min length (validation only) |
| `[StringLength(100, MinimumLength = 3)]` | Property | Max and min length |
| `[Column("col_name")]` | Property | Custom column name |
| `[Column(TypeName = "decimal(18,2)")]` | Property | Specific database type |
| `[Table("tbl_name")]` | Class | Custom table name |
| `[Table("tbl", Schema = "sales")]` | Class | Table with schema |
| `[NotMapped]` | Property / Class | Exclude from the database |
| `[ForeignKey("CategoryId")]` | Property | Defines FK relationship |
| `[InverseProperty("Orders")]` | Property | Pairs navigation properties |
| `[DatabaseGenerated(DatabaseGeneratedOption.Identity)]` | Property | Auto-generated on insert |
| `[DatabaseGenerated(DatabaseGeneratedOption.Computed)]` | Property | Generated on insert/update |
| `[DatabaseGenerated(DatabaseGeneratedOption.None)]` | Property | Never auto-generated (manual key) |
| `[Index(nameof(Email), IsUnique = true)]` | Class | Creates an index (EF Core 5+) |
| `[Timestamp]` | `byte[]` property | Concurrency token (row version) |
| `[ConcurrencyCheck]` | Property | Used in optimistic concurrency |
| `[Precision(18, 2)]` | Property | Decimal precision (EF Core 6+) |
| `[Unicode(false)]` | Property | `varchar` instead of `nvarchar` (EF Core 6+) |
| `[Owned]` | Class | Value object owned by another entity |
| `[Keyless]` | Class | Entity with no primary key (views/queries) |
| `[EmailAddress]` | Property | Validation only |
| `[Range(1, 100)]` | Property | Validation only |
| `[RegularExpression("...")]` | Property | Validation only |

> **Tip:** Attributes like `[EmailAddress]`, `[Range]`, and `[RegularExpression]` are **validation** attributes. EF Core ignores them for schema creation, but ASP.NET Core model validation uses them.

### 4.2 Example Entity

```csharp
[Table("Users", Schema = "auth")]
[Index(nameof(Email), IsUnique = true)]
public class User
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }

    [Required]
    [MaxLength(100)]
    public string Name { get; set; } = string.Empty;

    [Required]
    [EmailAddress]
    [MaxLength(255)]
    public string Email { get; set; } = string.Empty;

    [Column("birth_date", TypeName = "date")]
    public DateTime? BirthDate { get; set; }

    [Precision(18, 2)]
    public decimal Balance { get; set; }

    [NotMapped]
    public string DisplayName => $"{Name} <{Email}>";

    [Timestamp]
    public byte[]? RowVersion { get; set; }

    // Navigation property
    public ICollection<Order> Orders { get; set; } = new List<Order>();
}
```

---

## 5. Fluent API

Fluent API is configured in `OnModelCreating` and takes **priority** over data annotations. It can do things annotations cannot (composite keys, many-to-many config, etc).

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Product>(entity =>
    {
        entity.ToTable("Products");
        entity.HasKey(p => p.Id);

        entity.Property(p => p.Name)
              .IsRequired()
              .HasMaxLength(200);

        entity.Property(p => p.Price)
              .HasPrecision(18, 2)
              .HasDefaultValue(0m);

        entity.HasIndex(p => p.Name).IsUnique();

        entity.Property(p => p.CreatedAt)
              .HasDefaultValueSql("CURRENT_TIMESTAMP");
    });

    // Composite key
    modelBuilder.Entity<OrderItem>()
        .HasKey(oi => new { oi.OrderId, oi.ProductId });

    // Global query filter (soft delete)
    modelBuilder.Entity<Product>().HasQueryFilter(p => !p.IsDeleted);

    // Seed data
    modelBuilder.Entity<Category>().HasData(
        new Category { Id = 1, Name = "Electronics" },
        new Category { Id = 2, Name = "Books" });

    // Apply all IEntityTypeConfiguration<T> classes in the assembly
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

| Annotation | Fluent API Equivalent |
|------------|----------------------|
| `[Key]` | `.HasKey(x => x.Id)` |
| `[Required]` | `.IsRequired()` |
| `[MaxLength(50)]` | `.HasMaxLength(50)` |
| `[Column("x")]` | `.HasColumnName("x")` |
| `[Table("x")]` | `.ToTable("x")` |
| `[NotMapped]` | `.Ignore(x => x.Prop)` |
| `[Index]` | `.HasIndex(x => x.Prop)` |
| `[ForeignKey]` | `.HasForeignKey(x => x.FkProp)` |
| `[Timestamp]` | `.IsRowVersion()` |

---

## 6. Relationships

### 6.1 One-to-Many

One `Category` has many `Products`.

```csharp
public class Category
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;

    public ICollection<Product> Products { get; set; } = new List<Product>();
}

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;

    public int CategoryId { get; set; }                  // foreign key
    [ForeignKey(nameof(CategoryId))]
    public Category Category { get; set; } = null!;      // navigation
}
```

Fluent API equivalent:

```csharp
modelBuilder.Entity<Product>()
    .HasOne(p => p.Category)
    .WithMany(c => c.Products)
    .HasForeignKey(p => p.CategoryId)
    .OnDelete(DeleteBehavior.Cascade);
```

| `DeleteBehavior` | Effect |
|------------------|--------|
| `Cascade` | Delete dependents when principal is deleted |
| `Restrict` | Throw an error if dependents exist |
| `SetNull` | Set the FK to `NULL` |
| `NoAction` | Database decides (usually error) |

### 6.2 One-to-One

```csharp
public class User
{
    public int Id { get; set; }
    public UserProfile? Profile { get; set; }
}

public class UserProfile
{
    public int Id { get; set; }
    public string Bio { get; set; } = string.Empty;

    public int UserId { get; set; }
    public User User { get; set; } = null!;
}
```

```csharp
modelBuilder.Entity<User>()
    .HasOne(u => u.Profile)
    .WithOne(p => p.User)
    .HasForeignKey<UserProfile>(p => p.UserId);
```

### 6.3 Many-to-Many

EF Core 5+ creates the join table automatically.

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public ICollection<Course> Courses { get; set; } = new List<Course>();
}

public class Course
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public ICollection<Student> Students { get; set; } = new List<Student>();
}
```

With a custom join entity (extra columns such as `EnrolledOn`):

```csharp
modelBuilder.Entity<Student>()
    .HasMany(s => s.Courses)
    .WithMany(c => c.Students)
    .UsingEntity<Enrollment>();
```

---

## 7. Connecting to Databases

### 7.1 Connection Strings Overview

| Database | Provider Method | Default Port |
|----------|-----------------|--------------|
| SQL Server | `UseSqlServer(...)` | `1433` |
| PostgreSQL | `UseNpgsql(...)` | `5432` |
| MySQL / MariaDB | `UseMySql(..., ServerVersion.AutoDetect(...))` | `3306` |
| SQLite | `UseSqlite(...)` | n/a (file) |
| Oracle | `UseOracle(...)` | `1521` |
| MongoDB | `UseMongoDB(client, dbName)` | `27017` |
| In-Memory | `UseInMemoryDatabase(name)` | n/a |

### 7.2 SQL Server

`appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost,1433;Database=MyAppDb;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;"
  }
}
```

`Program.cs`:

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        sql => sql.EnableRetryOnFailure()));
```

Other common SQL Server connection strings:

```text
# Windows authentication
Server=localhost;Database=MyAppDb;Trusted_Connection=True;TrustServerCertificate=True;

# LocalDB
Server=(localdb)\MSSQLLocalDB;Database=MyAppDb;Trusted_Connection=True;

# Azure SQL
Server=tcp:myserver.database.windows.net,1433;Database=MyAppDb;User ID=user;Password=pass;Encrypt=True;
```

### 7.3 PostgreSQL

```json
"DefaultConnection": "Host=localhost;Port=5432;Database=myappdb;Username=postgres;Password=postgres"
```

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseNpgsql(
        builder.Configuration.GetConnectionString("DefaultConnection"),
        npgsql => npgsql.EnableRetryOnFailure()));
```

> PostgreSQL tip: Npgsql maps `DateTime` to `timestamptz` and requires UTC values. Use `DateTime.UtcNow` rather than `DateTime.Now`.

### 7.4 MySQL / MariaDB

```json
"DefaultConnection": "Server=localhost;Port=3306;Database=myappdb;User=root;Password=rootpass;"
```

```csharp
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseMySql(connectionString, ServerVersion.AutoDetect(connectionString)));
```

### 7.5 SQLite

```json
"DefaultConnection": "Data Source=app.db"
```

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection")));
```

SQLite needs no server or Docker; the database is a single file created on first migration.

### 7.6 Oracle

```json
"DefaultConnection": "User Id=system;Password=oracle;Data Source=localhost:1521/FREEPDB1"
```

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseOracle(builder.Configuration.GetConnectionString("DefaultConnection")));
```

### 7.7 In-Memory (Testing)

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseInMemoryDatabase("TestDb"));
```

> The in-memory provider is **not** a relational database: no constraints, no transactions, no raw SQL. Prefer SQLite in-memory (`Data Source=:memory:`) for more realistic tests.

### 7.8 Storing Connection Strings Safely

Never commit passwords to source control.

| Method | Use For | Command / Example |
|--------|---------|-------------------|
| User Secrets | Local development | `dotnet user-secrets init` then `dotnet user-secrets set "ConnectionStrings:DefaultConnection" "..."` |
| Environment variables | Docker / CI / production | `ConnectionStrings__DefaultConnection="..."` (double underscore) |
| Azure Key Vault / AWS Secrets Manager | Production | Configuration provider packages |

```bash
# Linux/macOS
export ConnectionStrings__DefaultConnection="Host=localhost;Database=myappdb;Username=postgres;Password=postgres"

# Windows PowerShell
$env:ConnectionStrings__DefaultConnection = "Host=localhost;Database=myappdb;Username=postgres;Password=postgres"
```

---

## 8. Running Databases in Docker

### 8.1 Docker Run Commands

#### SQL Server

```bash
docker run -d --name sqlserver \
  -e "ACCEPT_EULA=Y" \
  -e "MSSQL_SA_PASSWORD=YourStrong@Passw0rd" \
  -p 1433:1433 \
  -v sqlserver_data:/var/opt/mssql \
  mcr.microsoft.com/mssql/server:2022-latest
```

> On Apple Silicon (M1/M2/M3), add `--platform linux/amd64` or use `mcr.microsoft.com/azure-sql-edge`.

#### PostgreSQL

```bash
docker run -d --name postgres \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=myappdb \
  -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:16
```

#### MySQL

```bash
docker run -d --name mysql \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=myappdb \
  -p 3306:3306 \
  -v mysql_data:/var/lib/mysql \
  mysql:8
```

#### MariaDB

```bash
docker run -d --name mariadb \
  -e MARIADB_ROOT_PASSWORD=rootpass \
  -e MARIADB_DATABASE=myappdb \
  -p 3306:3306 \
  -v mariadb_data:/var/lib/mysql \
  mariadb:11
```

#### Oracle (Free)

```bash
docker run -d --name oracle \
  -e ORACLE_PASSWORD=oracle \
  -p 1521:1521 \
  -v oracle_data:/opt/oracle/oradata \
  gvenzl/oracle-free:latest
```

#### MongoDB

```bash
docker run -d --name mongo \
  -e MONGO_INITDB_ROOT_USERNAME=admin \
  -e MONGO_INITDB_ROOT_PASSWORD=password \
  -p 27017:27017 \
  -v mongo_data:/data/db \
  mongo:7
```

| Flag | Meaning |
|------|---------|
| `-d` | Run in the background (detached) |
| `--name` | Container name |
| `-e` | Environment variable |
| `-p host:container` | Port mapping |
| `-v name:path` | Persistent volume so data survives container removal |

Useful Docker commands:

```bash
docker ps                   # running containers
docker ps -a                # all containers
docker logs sqlserver       # view logs (check the DB started correctly)
docker stop sqlserver       # stop
docker start sqlserver      # start again (data preserved by volume)
docker rm -f sqlserver      # remove container
docker volume ls            # list volumes
docker exec -it postgres psql -U postgres -d myappdb   # open a SQL shell
```

### 8.2 Docker Compose (Multiple Databases)

`docker-compose.yml`:

```yaml
services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    container_name: sqlserver
    environment:
      ACCEPT_EULA: "Y"
      MSSQL_SA_PASSWORD: "YourStrong@Passw0rd"
    ports:
      - "1433:1433"
    volumes:
      - sqlserver_data:/var/opt/mssql

  postgres:
    image: postgres:16
    container_name: postgres
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: myappdb
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

  mysql:
    image: mysql:8
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: myappdb
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  sqlserver_data:
  postgres_data:
  mysql_data:
```

```bash
docker compose up -d              # start everything
docker compose up -d postgres     # start only one service
docker compose logs -f postgres   # follow logs
docker compose down               # stop and remove containers (keeps volumes)
docker compose down -v            # also delete volumes (wipes data!)
```

### 8.3 Connecting Your App to the Container

When your .NET app runs **on your machine** (not in Docker), connect through the **published port on `localhost`**.

| Database | Connection String |
|----------|-------------------|
| SQL Server | `Server=localhost,1433;Database=MyAppDb;User Id=sa;Password=YourStrong@Passw0rd;TrustServerCertificate=True;` |
| PostgreSQL | `Host=localhost;Port=5432;Database=myappdb;Username=postgres;Password=postgres` |
| MySQL | `Server=localhost;Port=3306;Database=myappdb;User=root;Password=rootpass;` |
| Oracle | `User Id=system;Password=oracle;Data Source=localhost:1521/FREEPDB1` |
| MongoDB | `mongodb://admin:password@localhost:27017` |

Typical workflow:

```bash
docker compose up -d                       # 1. start database
dotnet ef migrations add InitialCreate     # 2. create migration
dotnet ef database update                  # 3. apply it to the container DB
dotnet run                                 # 4. run the app
```

### 8.4 App and Db Both in Docker

When both run in Docker Compose, use the **service name** as the host (not `localhost`), and the **container port**.

```yaml
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      ConnectionStrings__DefaultConnection: "Host=postgres;Port=5432;Database=myappdb;Username=postgres;Password=postgres"
    depends_on:
      postgres:
        condition: service_healthy

  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: myappdb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
```

| Where is your app running? | Host to use |
|----------------------------|-------------|
| On your machine, DB in Docker | `localhost` + published port |
| In Docker Compose with DB | Service name (e.g. `postgres`) + container port |
| In Docker, DB on your host machine | `host.docker.internal` |

Apply migrations at startup (development convenience only):

```csharp
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();   // applies pending migrations
}
```

---

## 9. Migrations

| Command | Purpose |
|---------|---------|
| `dotnet ef migrations add <Name>` | Create a new migration |
| `dotnet ef database update` | Apply all pending migrations |
| `dotnet ef database update <Name>` | Migrate to a specific migration |
| `dotnet ef database update 0` | Revert all migrations |
| `dotnet ef migrations remove` | Remove the last (unapplied) migration |
| `dotnet ef migrations list` | List migrations and applied status |
| `dotnet ef migrations script` | Generate SQL script for all migrations |
| `dotnet ef migrations script <From> <To>` | SQL script between two migrations |
| `dotnet ef database drop` | Delete the database |
| `dotnet ef dbcontext scaffold "<conn>" <Provider>` | Generate entities from an existing DB |

Useful options:

```bash
# Project split (DbContext in a library, startup project is the API)
dotnet ef migrations add Init --project Data --startup-project Api

# Custom output folder
dotnet ef migrations add Init --output-dir Data/Migrations

# Choose a context when you have several
dotnet ef migrations add Init --context AppDbContext
```

Database-first scaffolding example:

```bash
dotnet ef dbcontext scaffold \
  "Host=localhost;Database=myappdb;Username=postgres;Password=postgres" \
  Npgsql.EntityFrameworkCore.PostgreSQL \
  --output-dir Models --context-dir Data --data-annotations
```

> `--data-annotations` generates attributes instead of Fluent API configuration.

---

## 10. CRUD Operations

```csharp
// CREATE
var product = new Product { Name = "Laptop", Price = 999.99m };
context.Products.Add(product);
await context.SaveChangesAsync();           // product.Id is now populated

context.Products.AddRange(product1, product2);

// READ
var all = await context.Products.ToListAsync();
var one = await context.Products.FindAsync(1);                       // by primary key
var first = await context.Products.FirstOrDefaultAsync(p => p.Name == "Laptop");

// UPDATE
var p = await context.Products.FindAsync(1);
if (p is not null)
{
    p.Price = 899.99m;                      // change tracked automatically
    await context.SaveChangesAsync();
}

// Bulk update without loading (EF Core 7+)
await context.Products
    .Where(p => p.Price < 10)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, p => p.Price * 1.1m));

// DELETE
context.Products.Remove(p);
await context.SaveChangesAsync();

// Bulk delete without loading (EF Core 7+)
await context.Products.Where(p => p.IsDeleted).ExecuteDeleteAsync();
```

| Entity State | Meaning |
|--------------|---------|
| `Added` | Will be `INSERT`ed on save |
| `Modified` | Will be `UPDATE`d on save |
| `Deleted` | Will be `DELETE`d on save |
| `Unchanged` | Tracked, no changes |
| `Detached` | Not tracked by the context |

Transactions:

```csharp
using var transaction = await context.Database.BeginTransactionAsync();
try
{
    context.Orders.Add(order);
    await context.SaveChangesAsync();

    context.Payments.Add(payment);
    await context.SaveChangesAsync();

    await transaction.CommitAsync();
}
catch
{
    await transaction.RollbackAsync();
    throw;
}
```

---

## 11. Querying

### 11.1 LINQ Queries

```csharp
var expensive = await context.Products
    .Where(p => p.Price > 100)
    .OrderByDescending(p => p.Price)
    .Skip(20).Take(10)                       // pagination
    .Select(p => new { p.Id, p.Name })       // projection
    .ToListAsync();

var count = await context.Products.CountAsync();
var any = await context.Products.AnyAsync(p => p.Price > 1000);
var avg = await context.Products.AverageAsync(p => p.Price);

var grouped = await context.Products
    .GroupBy(p => p.CategoryId)
    .Select(g => new { CategoryId = g.Key, Count = g.Count() })
    .ToListAsync();
```

### 11.2 Loading Related Data

| Strategy | Syntax | Notes |
|----------|--------|-------|
| **Eager** | `.Include(x => x.Related)` | Loads in the same query; most common |
| **Eager (nested)** | `.Include(a => a.B).ThenInclude(b => b.C)` | Multi-level |
| **Explicit** | `context.Entry(x).Collection(c => c.Items).Load()` | Load on demand |
| **Lazy** | Needs `Microsoft.EntityFrameworkCore.Proxies` + `UseLazyLoadingProxies()` | Can cause N+1 queries |

```csharp
var categories = await context.Categories
    .Include(c => c.Products)
    .ThenInclude(p => p.Reviews)
    .AsSplitQuery()                          // avoid huge cartesian joins
    .ToListAsync();
```

### 11.3 Raw SQL

```csharp
// Query entities
var products = await context.Products
    .FromSqlInterpolated($"SELECT * FROM Products WHERE Price > {minPrice}")
    .ToListAsync();

// Non-query (INSERT / UPDATE / DELETE)
int rows = await context.Database
    .ExecuteSqlInterpolatedAsync($"UPDATE Products SET Price = Price * 1.1 WHERE CategoryId = {id}");
```

> **Security:** Use `FromSqlInterpolated` / parameters, never string concatenation, to avoid SQL injection.

---

## 12. Performance Tips

| Tip | Example |
|-----|---------|
| Use `AsNoTracking()` for read-only queries | `context.Products.AsNoTracking().ToListAsync()` |
| Project only the columns you need | `.Select(p => new ProductDto { ... })` |
| Always paginate large lists | `.Skip(n).Take(m)` |
| Avoid N+1 queries | Use `.Include()` or projection |
| Use `AsSplitQuery()` for multiple collection includes | Prevents cartesian explosion |
| Use bulk operations | `ExecuteUpdateAsync` / `ExecuteDeleteAsync` |
| Batch inserts | `AddRange` then a single `SaveChangesAsync` |
| Add indexes on filtered/joined columns | `[Index(nameof(Email))]` |
| Use compiled queries for hot paths | `EF.CompileAsyncQuery(...)` |
| Enable retry on transient failures | `EnableRetryOnFailure()` |
| Keep `DbContext` short-lived | Register with `AddDbContext` (scoped lifetime) |
| Use `AddDbContextPool` for high throughput | `builder.Services.AddDbContextPool<AppDbContext>(...)` |

Logging generated SQL during development:

```csharp
options.UseNpgsql(connString)
       .LogTo(Console.WriteLine, LogLevel.Information)
       .EnableSensitiveDataLogging();   // development only!
```

---

## 13. Troubleshooting

| Problem | Likely Cause and Fix |
|---------|----------------------|
| `A network-related or instance-specific error` | Container not running/ready, wrong port, or wrong host. Check `docker ps` and `docker logs`. |
| `Login failed for user 'sa'` | SQL Server password doesn't meet complexity rules (8+ chars, upper, lower, digit, symbol) or mismatch with connection string. |
| `The certificate chain was issued by an authority that is not trusted` | Add `TrustServerCertificate=True` to the SQL Server connection string (dev only). |
| `Connection refused` from inside a container | You used `localhost`; use the compose service name instead. |
| `Unable to create a 'DbContext' of type ''` | Add `Microsoft.EntityFrameworkCore.Design`, or pass `--startup-project`. A parameterless factory (`IDesignTimeDbContextFactory<T>`) also helps. |
| `Cannot write DateTime with Kind=Local to timestamptz` (PostgreSQL) | Use `DateTime.UtcNow`. |
| `Pending model changes` / schema mismatch | Run `dotnet ef migrations add <Name>` then `dotnet ef database update`. |
| `There is already an object named 'X' in the database` | Database was created outside of migrations. Drop it or baseline the migration. |
| `A second operation was started on this context` | Don't share a `DbContext` across threads; `await` every async call. |
| Container data disappeared | You removed the volume (`docker compose down -v`) or didn't mount one. |
| `MySqlConnector: Unable to connect` right after start | MySQL takes a while to initialize. Add a healthcheck or retry logic. |
| Apple Silicon: SQL Server image fails | Use `--platform linux/amd64` or `mcr.microsoft.com/azure-sql-edge`. |

Design-time factory (helps `dotnet ef` find your context when `Program.cs` is complex):

```csharp
public class AppDbContextFactory : IDesignTimeDbContextFactory<AppDbContext>
{
    public AppDbContext CreateDbContext(string[] args)
    {
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseNpgsql("Host=localhost;Database=myappdb;Username=postgres;Password=postgres")
            .Options;

        return new AppDbContext(options);
    }
}
```