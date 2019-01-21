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

**Queryable.Skip(int count)**
Skip read \<N> rows from source.

```csharp
// create connection(foe example SQL)
IDbConnection conn = new SqlConnection("some connection string");
var db = new DatabaseContext(conn);
var dataFound = db.QueryToTable("dbo.tUsers")
    .Skip(1)
    .ToList();
    // SELECT * FROM tUser ORDER BY (SELECT NULL) OFFSET 1 ROWS
    // dataFound:
    // [
    //  { Id: 41, UserName: 'Dzianis', Age: 26 },
    //  { Id: 72, UserName: 'Katua', Age: 33 }
    //]
```

**Attention! All count arguments for skip operator calls will summarized:**
```csharp
var dataFound = db.QueryToTable("dbo.tUsers")
    .Skip(1)
    .Skip(1)
    .ToList();
    // SELECT * FROM tUser ORDER BY (SELECT NULL) OFFSET 2 ROWS
    // dataFound:
    // [{ Id: 72, UserName: 'Katua', Age: 33 }]
```
