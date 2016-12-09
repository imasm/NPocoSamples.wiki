# Queries with relations

## Many-To-One

### Using Foreign reference 

* available for includes when writing LINQ queries.
* insert/update referenced primary keys when inserting (CategoryId in this case)

```csharp
[TableName("Products")]
[PrimaryKey("ProductId")]
public class ProductWithForeign
{
    public int ProductId { get; set; }
    public string ProductName { get; set; }
    public int? SupplierId { get; set; }
    // public int? CategoryId { get; set; } Quit with many-to-one reference
    public string QuantityPerUnit { get; set; }
    public decimal? UnitPrice { get; set; }
    public short? UnitsInStock { get; set; }
    public short? UnitsOnOrder { get; set; }
    public short? ReorderLevel { get; set; }
    public bool Discontinued { get; set; }

    // Many-To-One
    [Reference(ReferenceType.Foreign, ColumnName = "CategoryId", ReferenceMemberName = "CategoryId")]
    public Category Category { get; set; }
}
```

```csharp
 ProductWithForeign product = db.Query<ProductWithForeign>()
                                .Include(x => x.Category)
                                .FirstOrDefault(x=>x.ProductId == 1);
```


### Using OneToOne reference 

* available for includes when writing LINQ queries
* a way to have both the object and foreign key value on the object

```csharp
TableName("Products")]
[PrimaryKey("ProductId")]
public class ProductWithOneToOne
{
    public int ProductId { get; set; }
    public string ProductName { get; set; }
    public int? SupplierId { get; set; }
    public int? CategoryId { get; set; } // With one-to-one, this is allowed
    public string QuantityPerUnit { get; set; }
    public decimal? UnitPrice { get; set; }
    public short? UnitsInStock { get; set; }
    public short? UnitsOnOrder { get; set; }
    public short? ReorderLevel { get; set; }
    public bool Discontinued { get; set; }
    
    [Reference(ReferenceType.OneToOne, ColumnName = "CategoryId", ReferenceMemberName = "CategoryId")]
    public Category Category { get; set; }
}
```

```csharp
ProductWithOneToOne product = db.Query<ProductWithOneToOne>()
                                .Include(x => x.Category)
                                .FirstOrDefault(x => x.ProductId == 1);
```


## One-To-Many

### Using OneToMany reference

One to Many references are:
* available for 1 IncludeMany when writing LINQ queries
* available to use in db.FetchOneToMany

```csharp
[TableName("Orders")]
[PrimaryKey("OrderId")]
public class Order
{
    public int OrderId { get; set; }
    public string CustomerId { get; set; }
    public int? EmployeeId { get; set; }
    public DateTime? OrderDate { get; set; }
    public DateTime? RequiredDate { get; set; }
    public DateTime? ShippedDate { get; set; }
    public int? ShipVia { get; set; }
    public decimal? Freight { get; set; }
    public string ShipName { get; set; }
    public string ShipAddress { get; set; }
    public string ShipCity { get; set; }
    public string ShipRegion { get; set; }
    public string ShipPostalCode { get; set; }
    public string ShipCountry { get; set; }

    [Reference(ReferenceType.Many, ColumnName = "OrderId", ReferenceMemberName = "OrderId")]
    public List<OrderDetails> Details { get; set; }
}
```

#### IncludeMany
```csharp
Order order = db.Query<Order>()
                .IncludeMany(x => x.Details)
                .FirstOrDefault(x => x.OrderId == 10248);
```


#### FetchOneToMany

* Using *null npoco_details* to sepearate master and Details.
* *details* is the referenced property name. 

```csharp
List<Order> orders = db.FetchOneToMany<Order>(x => x.Details,
                @"select o.*, null npoco_details, d.*
                    from orders o
                    left join dbo.[Order Details] d on (o.OrderId = d.OrderId)
                    where o.OrderId = @0", 10248);
```