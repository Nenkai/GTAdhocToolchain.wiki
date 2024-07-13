# Sqlite API

> [!WARNING]
> GT6 and above.

[< MSqlite Reference Class >](https://nenkai.github.io/GTAdhocAPI/html/classpdistd_1_1_m_sqlite.html)

## Open Database

```c
var sqlite = pdistd::MSqlite();
sqlite.open(path);

// You can also use pdistd::MSqlite(path, buffer_size, flags, salsa_key); // 
```

## Execute Query
```c
var res = SQLITE.execute0(sql); // No params
res = SQLITE.execute(sql, params); // With params - '?' characters are replaced with param names

if (res == SQLITE_OK)
{
    // ...
} 
```

## Query Rows
```c
// Example:
var rows = sqlite.executeQuery("SELECT * FROM COURSE ORDER BY ID");
foreach (var row in rows)
{
    var [col1, col2, ...] = row;
}

// Query all values of 1 column
var column_values = sqlite.executeQuery1C(sql);

// Query one column of one row
var cell = sqlite.executeQuery1R1C(sql);

```

## Row Count
```c
var row_count = sqlite.count(sql, params);
```

## Query (Objects with attribute)

These return STRecord

```c
var rows = sqlite.query(sql, params);
foreach (var row in res)
{
   var col_value = row.col;
}

// List
var list = sqlite.queryList(sql, params);

// One row
var row = sqlite.query1(sql, params);
```

## Transaction
```c
sqlite.begin();

// ...

sqlite.commit();
```

## Execute Transaction
```c
sqlite.executeTransaction(sql_query_array) // Array<String, Array<Object>>
```


