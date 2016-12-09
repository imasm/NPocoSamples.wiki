# Simple queries

## Get by primary key

Query an object by its primary key

```csharp
Product result = db.SingleById<Product>(1);
Product result = db.SingleById<Product>(-123); // Throws an exception
Product result = db.SingleOrDefaultById<Product>(1);
``` 

## Get all items

```csharp
List<Product> products = db.Fetch<Product>();
IEnumerable<Product> products = db.Query<Product>().ToEnumerable();
```

## Linq Query

```csharp
List<Product> products = db.Query<Product>()
                                    .where(x=>x.CategoryId == 1)
                                    .ToList();
``` 