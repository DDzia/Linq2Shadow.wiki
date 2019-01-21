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
</table>
</details>
<br/>

**Queryable.Take(int count)**
Take \<N> rows only. If length of result set will less than N rows then returned all available rows.

```csharp
// create connection(foe example SQL)
IDbConnection conn = new SqlConnection("some connection string");
var db = new DatabaseContext(conn);
var dataFound = db.QueryToTable("dbo.tUsers")
    .Take(1)
    .ToList();
    // SELECT * FROM tUser ORDER BY (SELECT NULL) OFFSET 0 ROWS FETCH NEXT 1 ROWS ONLY
    // dataFound:
    // [{ Id: 51, UserName: 'Alex', Age: 32 }]
```

```csharp
// create connection(foe example SQL)
var dataFound = db.QueryToTable("dbo.tUsers")
    .Take(4)
    .ToList();
    // SELECT * FROM tUser ORDER BY (SELECT NULL) OFFSET 0 ROWS FETCH NEXT 4 ROWS ONLY
    // dataFound:
    // [
    //  { Id: 51, UserName: 'Alex', Age: 32 },
    //  { Id: 41, UserName: 'Dzianis', Age: 26 },
    //  { Id: 72, UserName: 'Katua', Age: 33 }
    // ]
```

**Attention! Only last call for operator take will used:**
```csharp
var dataFound = db.QueryToTable("dbo.tUsers")
    .Take(1)
    .Take(2)
    .ToList();
    // SELECT * FROM tUser ORDER BY (SELECT NULL) OFFSET 0 ROWS FETCH NEXT 2 ROWS ONLY
    // dataFound:
    // [
    //  { Id: 51, UserName: 'Alex', Age: 32 },
    //  { Id: 41, UserName: 'Dzianis', Age: 26 }
    // ]
```
