# Queries

## Simple queries 
### Get by primary key


```csharp
Product result = db.SingleById<Product>(1);
Product result = db.SingleById<Product>(-123); // Throws an exception if Id is not found
Product result = db.SingleOrDefaultById<Product>(1); // Returns null if Id is not found
``` 

### Get all items

* **Fetch** method returns a List
* **Query** method return an IEnumerable

```csharp
List<Product> products = db.Fetch<Product>();
IEnumerable<Product> products = db.Query<Product>().ToEnumerable();
```

## Linq Queries


#### Where
```csharp
List<Product> products = db.Query<Product>()
                           .where(x=>x.CategoryId == 1)
                           .ToList();
```

#### OrderBy
```csharp
List<Product> products = db.Query<Product>()
                           .OrderBy(x => x.ProductId)
                           .ToList();

List<Product> products = db.Query<Product>()
                           .OrderByDescending(x => x.ProductId)
                           .ToList();                           

List<Product> products = db.Query<Product>()
                           .OrderBy(x => x.CategoryId)
                           .ThenBy(x => x.ProductId)
                           .ToList();
```

#### First N
```csharp
List<Product> products = db.Query<Product>()
                           .Limit(10)
                           .ToList();
```

#### Count 
```csharp
int result = db.Query<Product>()
               .Where(x=>x.CategoryId == 1)
               .Count();
```

## Write your SQL


```csharp
List<Product> result = db.Fetch<Product>("select * from products");
IEnumerable<Product> result = db.Query<Product>("select * from products");
```



#### Arguments

Sql arguments are enumerated as @0, @1, @2,...

```csharp
Product reuslt = db.First<Product>("select * from products where ProductId = @0", 9999);
Product reuslt = db.FirstOrDefault<Product>("select * from products where ProductId = @0", 9999);
IEnumerable<Product> result = db.Query<Product>("select * from products where CategoryId=@0", 1);
```

 