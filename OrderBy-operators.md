<details><summary>Table of data for sample:</summary>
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
<tr>
  <td>61</td>
  <td>Dmitry</td>
  <td>32</td>
</tr>
</table>
</details>
<br/>

**Queryable.OrderBy[Descending]<T>(Expression<ShadowRow, T> member)**
Used to sort of data set via his attributes.

```csharp
// create connection(for example SQL)
IDbConnection conn = new SqlConnection("some connection string");
var db = new DatabaseContext(conn);
var dataFound = db.QueryToTable("dbo.tUsers")
    .OrderBy(x => x["Id"])
    .ToList();
    // SELECT * FROM tUser ORDER BY Id ASC
    // dataFound:
    // [
    //  { Id: 41, UserName: 'Dzianis', Age: 26 },
    //  { Id: 51, UserName: 'Alex', Age: 32 },
    //  { Id: 61, UserName: 'Dmitry', Age: 32 },
    //  { Id: 72, UserName: 'Katua', Age: 33 }
    // ]
```

```csharp
var dataFound = db.QueryToTable("dbo.tUsers")
    .OrderByDescending(x => x["Age"])
    .ToList();
    // SELECT * FROM tUser ORDER BY Age DESC
    // dataFound:
    // [
    //  { Id: 72, UserName: 'Katua', Age: 33 },
    //  { Id: 51, UserName: 'Alex', Age: 32 },
    //  { Id: 61, UserName: 'Dmitry', Age: 32 },
    //  { Id: 41, UserName: 'Dzianis', Age: 26 }
    // ]
```

```csharp
var dataFound = db.QueryToTable("dbo.tUsers")
    .OrderBy(x => x["Id"])
      .ThenByDescending(x => x["UserName"])
    .ToList();
    // SELECT * FROM tUser ORDER BY Id ASC, UserName DESC
    // dataFound:
    // [
    //  { Id: 41, UserName: 'Dzianis', Age: 26 },
    //  { Id: 61, UserName: 'Dmitry', Age: 32 },
    //  { Id: 51, UserName: 'Alex', Age: 32 },
    //  { Id: 72, UserName: 'Katua', Age: 33 }
    // ]
```

**Attention! Only last chain of OrderBy operator call will used:**
```csharp
var dataFound = db.QueryToTable("dbo.tUsers")
    .OrderBy(x => x["Id"])
    .OrderByDescending(x => x["Id"])
    .ToList();
    // SELECT * FROM tUser ORDER BY Id DESC
    // dataFound:
    // [
    //  { Id: 72, UserName: 'Katua', Age: 33 },
    //  { Id: 61, UserName: 'Dmitry', Age: 32 },
    //  { Id: 51, UserName: 'Alex', Age: 32 },
    //  { Id: 72, UserName: 'Katua', Age: 33 }
    // ]
```
