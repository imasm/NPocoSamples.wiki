# Database constuctors

## Connection defined in App.Config

#### App.Config
```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <connectionStrings>
    <add name="Northwind" 
         connectionString="Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=NORTHWIND;..." 
         providerName="System.Data.SqlClient" />
  </connectionStrings>
</configuration>
```

Create database using the connection name.

```csharp
var db = new Database("Northwind");
```


## Passing the connection string and the provider name

```csharp
const string ConnectionString = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=NORTHWIND;...";
const string ProviderName = "System.Data.SqlClient";

var db = new Database(ConnectionString, ProviderName);
```

## Passing the connection string and the database type

```csharp
const string ConnectionString = @"Data Source=(localdb)\MSSQLLocalDB;Initial Catalog=NORTHWIND;...";

var db = new Database(ConnectionString, DatabaseType.SqlServer2012);
```