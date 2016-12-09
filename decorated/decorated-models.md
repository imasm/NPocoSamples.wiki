# Decorated Models

By default no mapping is required. NPoco will be assumed that the table name 
will be the class name and any property name matches a column in the table.
If the primary key its not specified, NPoco will assume that is 'Id'. 

## Category

```csharp
[TableName("Categories")]
[PrimaryKey("CategoryId")]
public class Category
{
    public int CategoryId { get; set; }
    public string CategoryName { get; set; }
    public string Description { get; set; }
    public byte[] Picture { get; set; }
}
```

## Customer

```csharp
[TableName("Customers")]
[PrimaryKey("CustomerId", AutoIncrement = false)]
public class Customer
{
    public string CustomerId { get; set; }
    public string CompanyName { get; set; }
    public string ContactName { get; set; }
    public string ContactTitle { get; set; }
    public string Address { get; set; }
    public string City { get; set; }
    public string Region { get; set; }
    public string PostalCode { get; set; }
    public string Country { get; set; }
    public string Phone { get; set; }
    public string Fax { get; set; }
}
```

## Product

```csharp
[TableName("Products")]
[PrimaryKey("ProductId")]
public class Product
{
    public int ProductId { get; set; }
    public string ProductName { get; set; }
    public int? SupplierId { get; set; }
    public int? CategoryId { get; set; }
    public string QuantityPerUnit { get; set; }
    public decimal? UnitPrice { get; set; }
    public short? UnitsInStock { get; set; }
    public short? UnitsOnOrder { get; set; }
    public short? ReorderLevel { get; set; }
    public bool Discontinued { get; set; }
}
```

## Order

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

## OrderDetails

```csharp
[TableName("Order details")]
[PrimaryKey(new [] { "OrderId", "ProductId" }, AutoIncrement = false)]
public class OrderDetails
{
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    public decimal UnitPrice { get; set; }
    public short Quantity { get; set; }
    public double Discount { get; set; }
}
```


