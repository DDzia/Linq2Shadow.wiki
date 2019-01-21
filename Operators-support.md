# Operators support

## Filtering
**Queryable.Where(Expression<Func<ShadowRow, bool>> predicate)**  
Helps filter data set via predicate expression.

```csharp
// create connection(foe example SQL)
IDbConnection conn = new SqlConnection("some connection string");
var db = new DatabaseContext(conn);

// building query to table "dbo.tUsers"
IQueryable query = db.QueryToTable("dbo.tUsers");
```

```csharp
var dataFound = query
    .Where(x => (string)x["UserName"] == "Dzianis") // get users which has attribute UserName are equal 'Dzianis'  
    .ToList(); // fetch data from table
    // SELECT * FROM dbo.tUsers WHERE UserName = 'Dzianis'
```

```csharp
var dataFound = query
    .Where(x => (string)x["UserName"] == "Dzianis" || (int)x["Age"] == 5)
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE UserName = 'Dzianis' OR Age = 5
```

```csharp
var dataFound = query
    .Where(x => ((string)x["UserName"] == "Dzianis" && (int)x["Id"] == 41) || (int)x["Age"] == 5)
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE (UserName = 'Dzianis' AND Id = 41) OR Age = 5
```

```csharp
var ids = new int [] { 0, 1, 2 };
var dataFound = query
    .Where(x => Enumerable.Contains(ids, (int)x["Id"]))
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE Id IN (0, 1, 2)
```

```csharp
var dataFound = query
    .Where(x => (string)x["UserName"].Contains("Dzianis"))
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE UserName LIKE '%Dzianis%'
```

```csharp
var dataFound = query
    .Where(x => (string)x["UserName"].StartsWith("Dzianis"))
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE UserName LIKE 'Dzianis%'
```


**Queryable.First[OrDefault]([Expression<Func<ShadowRow, bool>>] predicate)**  
Helps get first item of set. All previous Queryable calls was been accumulated 

## Paging
Queryable.Skip(int count)  
Queryable.Take(int count)  

## Aggregation
Queryable.Count([Expression<Func<ShadowRow, bool>>] predicate)