# Where operator

<details><summary>Table of data for samples:</summary>
<strong>[dbo].[tUsers]:</strong>
<table>
<tr>
  <th>Id</th>
  <th>UserName</th>
  <th>Age</th>
</tr>
<tr>
  <td>51</td>
  <td>Alex</td>
  <td>32</td>
</tr>
<tr>
  <td>41</td>
  <td>Dzianis</td>
  <td>26</td>
</tr>
<tr>
  <td>72</td>
  <td>Katua</td>
  <td>33</td>
</tr>
</table>
</details>
<br/>

**Queryable.Where(Expression<Func<ShadowRow, bool>> predicate)**
Helps filter data set via predicate expression.
_Preparation code for all samples:_
```csharp
// create connection(foe example SQL)
IDbConnection conn = new SqlConnection("some connection string");
var db = new DatabaseContext(conn);
// building query to table "dbo.tUsers"
IQueryable query = db.QueryToTable("dbo.tUsers");
```
_Samples:_
```csharp
var dataFound = query
    .Where(x => (string)x["UserName"] == "Dzianis") // get users which has attribute UserName are equal 'Dzianis'
    .ToList(); // fetch data from table
    // SELECT * FROM dbo.tUsers WHERE UserName='Dzianis'
    // dataFound:
    // [{ Id: 41, UserName: 'Dzianis', Age: 26 }]
```
```csharp
var dataFound = query
    .Where(x => (string)x["UserName"] == "Dzianis" || (int)x["Age"] == 33)
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE UserName='Dzianis' OR Age=33
    // dataFound:
    // [
    //  { Id: 41, UserName: 'Dzianis', Age: 26 },
    //  { Id: 72, UserName: 'Katua', Age: 33 }
    //]
```
```csharp
var dataFound = query
    .Where(x => ((string)x["UserName"] == "Dzianis" && (int)x["Id"] == 41) || (int)x["Age"] == 5)
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE (UserName='Dzianis' AND Id=41) OR Age=5
    // dataFound:
    // [{ Id: 41, UserName: 'Dzianis', Age: 26 }]
```
```csharp
var ids = new int [] { 26, 32 };
var dataFound = query
    .Where(x => Enumerable.Contains(ids, (int)x["Id"]))
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE Id IN (26, 32)
    // dataFound:
    // [
    //  { Id: 41, UserName: 'Dzianis', Age: 26 },
    //  { Id: 51, UserName: 'Alex', Age: 32 }
    //]
```
```csharp
var dataFound = query
    .Where(x => (string)x["UserName"].Contains("Dzianis"))
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE UserName LIKE '%Dzianis%'
    // dataFound:
    // [{ Id: 41, UserName: 'Dzianis', Age: 26 }]
```
```csharp
var dataFound = query
    .Where(x => (string)x["UserName"].StartsWith("Dzianis"))
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE UserName LIKE 'Dzianis%'
    // dataFound:
    // [{ Id: 41, UserName: 'Dzianis', Age: 26 }]
```
```csharp
var dataFound = query
    .Where(x => (string)x["UserName"].EndsWith("Dzianis"))
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE UserName LIKE '%Dzianis'
    // dataFound:
    // [{ Id: 41, UserName: 'Dzianis', Age: 26 }]
```
**Notice:** _Any **where** operators will be grouped by AND operator:_
```csharp
var dataFound = query
    .Where(x => (string)x["UserName"] == "Dzianis")
    .Where(x => (int)x["Id"] == 41)
    .ToList();
    // SELECT * FROM dbo.tUsers WHERE UserName='Dzianis' AND Id=41
    // dataFound:
    // [{ Id: 41, UserName: 'Dzianis', Age: 26 }]
```
