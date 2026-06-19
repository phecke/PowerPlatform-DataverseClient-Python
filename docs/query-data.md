---
title: Query Dataverse records
description: Learn how to use QueryBuilder, FetchXML, and SQL to query records from Microsoft Dataverse using the Python SDK.
ms.topic: how-to
ms.date: 06/17/2026
---

# Query Dataverse records

The Dataverse SDK for Python provides three complementary ways to read records: the fluent **QueryBuilder**, **FetchXML**, and **SQL**. QueryBuilder is the recommended approach for most scenarios — it builds correct queries automatically from composable Python expressions, so you never have to write or escape query syntax by hand. FetchXML gives you access to server-side features such as link-entity joins and aggregate queries. SQL provides a familiar T-SQL-like syntax for read-only queries with joins and aggregates.

After reading this article you will be able to choose the right query method for your scenario, build efficient Dataverse queries using each method, stream large result sets page-by-page, and discover the column and relationship names you need to build those queries.

## Prerequisites

- Python 3.10 or later installed.
- The `PowerPlatform-Dataverse-Client` package installed:

  ```bash
  pip install PowerPlatform-Dataverse-Client
  ```

- A `DataverseClient` instance connected to your Dataverse environment. See [Dataverse SDK for Python overview](overview.md) for authentication options.

## Why use QueryBuilder, FetchXML, or SQL

**QueryBuilder** generates correct query syntax automatically from standard Python comparison operators and method calls. It handles value formatting and column name casing for every supported filter type — equality, range, string matches, null checks, set membership, and more. You compose conditions as Python objects and chain them together; the SDK translates them at execution time.

Use **SQL** (`client.query.sql()`) when you need JOIN logic, aggregation (COUNT, SUM, AVG, MIN, MAX), GROUP BY, or OFFSET–FETCH pagination across multiple tables.

Use **FetchXML** (`client.query.fetchxml()`) when you need link-entity joins, aggregate queries, or other operations that the OData builder endpoint cannot express.

## Build a fluent query with QueryBuilder

Start a query by calling `client.query.builder()` with the table schema name, then chain the methods you need before calling `.execute()` to run it.

```python
from PowerPlatform.Dataverse.models import col

for record in (client.query.builder("account")
               .select("name", "revenue")
               .where(col("statecode") == 0)
               .where(col("revenue") > 1_000_000)
               .order_by("revenue", descending=True)
               .top(100)
               .page_size(50)
               .execute()):
    print(f"{record['name']}: {record['revenue']}")
```

`.execute()` collects all pages into a single `QueryResult` that you can iterate, call `len()` on, or convert to a pandas DataFrame with `.to_dataframe()`. At least one of `.select()`, `.where()`, `.top()`, or `.page_size()` must be called before `.execute()` to prevent accidental full-table scans.

> [!TIP]
> Use `.execute().to_dataframe()` to get a pandas DataFrame from any query result. Calling `.to_dataframe()` directly on the builder is deprecated — call it on the `QueryResult` returned by `.execute()` instead.

## Filter records with col() expressions

Import `col` from `PowerPlatform.Dataverse.models` and pass the result to `.where()`. Each call to `.where()` is AND-joined with the others.

### Comparison operators

Use standard Python operators for equality, inequality, and numeric comparisons:

```python
from PowerPlatform.Dataverse.models import col

query = (client.query.builder("contact")
         .where(col("statecode") == 0)          # equal
         .where(col("creditlimit") <= 500_000)   # less-than-or-equal
         .where(col("statecode") != 2))          # not-equal
```

### String filters

```python
query = (client.query.builder("contact")
         .where(col("email").contains("outlook.com"))
         .where(col("lastname").startswith("Smith")))
```

The `.like()` method accepts a `%`-wildcard pattern and compiles it to the closest equivalent:

| Pattern form | Example | Equivalent filter |
|---|---|---|
| `val%` | `like("Contoso%")` | startswith |
| `%val` | `like("%Ltd")` | endswith |
| `%val%` | `like("%Corp%")` | contains |
| No wildcard | `like("Contoso")` | exact equality |

```python
query = client.query.builder("account").where(col("name").like("Contoso%"))
```

> [!NOTE]
> Patterns with interior wildcards such as `"Con%oso"` raise a `ValueError`. Use `client.query.fetchxml()` or `client.query.sql()` for those patterns.

### Null checks and set membership

```python
query = (client.query.builder("contact")
         .where(col("telephone1").is_null())
         .where(col("statecode").in_([0, 1]))
         .where(col("creditlimit").between(10_000, 50_000)))
```

- `.is_null()` — column equals null
- `.is_not_null()` — column is not null
- `.in_(values)` — column value is in the provided list
- `.not_in(values)` — column value is not in the provided list
- `.between(lo, hi)` — column value is between `lo` and `hi` (inclusive)
- `.not_between(lo, hi)` — negation of `.between()`

### Raw OData escape hatch

When you need an OData function or syntax that `col()` does not cover, use `raw()`:

```python
from PowerPlatform.Dataverse.models import col, raw

query = (client.query.builder("account")
         .where(col("statecode") == 0)
         .where(raw("Microsoft.Dynamics.CRM.Today(PropertyName='createdon')")))
```

`raw()` is not deprecated — it is the intended fallback for OData expressions that have no typed equivalent.

## Compose OR, NOT, and grouped conditions

Use the `&` (AND), `|` (OR), and `~` (NOT) operators directly on filter expressions to compose complex conditions in a single `.where()` call:

```python
from PowerPlatform.Dataverse.models import col

# (statecode = 0 OR statecode = 1) AND revenue > 100,000
for record in (client.query.builder("account")
               .select("name", "revenue")
               .where(((col("statecode") == 0) | (col("statecode") == 1))
                      & (col("revenue") > 100_000))
               .execute()):
    print(record["name"])
```

```python
# Negation — exclude records where statecode = 2
for record in (client.query.builder("account")
               .where(~(col("statecode") == 2))
               .execute()):
    print(record["name"])
```

Multiple `.where()` calls are always AND-joined together. Use `|` inside a single `.where()` call to express OR logic between conditions.

## Sort, limit, and paginate results

### Sort results

Call `.order_by()` one or more times to sort. Each call adds a sort column; sorting respects the call order:

```python
results = (client.query.builder("account")
           .select("name", "revenue")
           .where(col("statecode") == 0)
           .order_by("revenue", descending=True)
           .order_by("name")
           .top(200)
           .execute())
```

### Limit total records

`.top(n)` limits the total number of records returned across all pages.

### Control page size

`.page_size(n)` sets how many records Dataverse returns per HTTP request. Combine it with `.top()` to bound both total records and per-request volume:

```python
results = (client.query.builder("account")
           .select("accountid", "name")
           .where(col("statecode") == 0)
           .order_by("name")
           .top(1_000)
           .page_size(200)
           .execute())
```

### Use records.list() for simple OData filter strings

`client.records.list()` is a shortcut for basic queries using a raw OData filter string. It is simpler but less composable than QueryBuilder:

```python
for record in client.records.list(
    "account",
    select=["name", "revenue"],
    filter="statecode eq 0",
    orderby=["revenue desc"],
    top=500,
    page_size=200,
):
    print(record["name"])
```

For anything beyond simple filter-and-select — composable expressions, formatted values, nested expand — prefer `client.query.builder()`.

## Request formatted values and annotations

Dataverse can return human-readable labels alongside raw values for choice columns, lookup fields, currency columns, and dates. Call `.include_formatted_values()` on the builder to request them:

```python
for record in (client.query.builder("account")
               .select("name", "statecode", "revenue")
               .include_formatted_values()
               .execute()):
    status = record["statecode@OData.Community.Display.V1.FormattedValue"]
    print(f"{record['name']}: {status}")
```

Formatted values appear in the record under the key `"column@OData.Community.Display.V1.FormattedValue"`.

You can also request formatted values when using `client.records.list()` via the `include_annotations` parameter:

```python
result = client.records.list(
    "account",
    select=["name", "statecode"],
    include_annotations="OData.Community.Display.V1.FormattedValue",
)
for record in result:
    label = record.get("statecode@OData.Community.Display.V1.FormattedValue")
    print(f"{record['name']}: {label}")
```

To request all available annotations, call `.include_annotations()` on the builder (it defaults to `"*"`):

```python
builder = (client.query.builder("account")
           .select("name", "_ownerid_value")
           .include_annotations())
```

## Expand related records with ExpandOption

Use `.expand()` to fetch related records in the same request. Pass an `ExpandOption` object to control which columns and how many related records are returned:

```python
from PowerPlatform.Dataverse.models import ExpandOption

for record in (client.query.builder("contact")
               .select("fullname")
               .expand(ExpandOption("parentcustomerid_account").select("name"))
               .execute()):
    acct = record.get("parentcustomerid_account") or {}
    print(f"{record['fullname']} -> {acct.get('name')}")
```

`ExpandOption` supports the following methods for the expanded collection:

| Method | What it does |
|---|---|
| `.select(*columns)` | Return only the listed columns from the expanded records |
| `.filter(filter_str)` | Apply an OData filter string to the expanded collection |
| `.order_by(column, descending=False)` | Sort the expanded collection |
| `.top(count)` | Limit how many expanded records are returned |

```python
# Expand related tasks: subject contains "Task", sorted newest first, capped at 5
for record in (client.query.builder("account")
               .select("name")
               .expand(ExpandOption("Account_Tasks")
                       .select("subject", "createdon")
                       .filter("contains(subject,'Task')")
                       .order_by("createdon", descending=True)
                       .top(5))
               .execute()):
    print(record["name"], record.get("Account_Tasks"))
```

> [!NOTE]
> Navigation property names are case-sensitive. Use `client.query.odata_expands()` to discover the exact names for a table — see [Discover table columns and navigation properties](#discover-table-columns-and-navigation-properties).

## Stream large result sets with execute_pages()

`.execute()` collects all pages into memory before returning. For large result sets, use `.execute_pages()` instead — it yields one page at a time so memory usage stays flat:

```python
from PowerPlatform.Dataverse.models import col

for page_num, page in enumerate(
    client.query.builder("account")
    .select("accountid", "name", "revenue")
    .where(col("statecode") == 0)
    .order_by("name")
    .page_size(500)
    .execute_pages()
):
    print(f"Page {page_num + 1}: {len(page)} records")
    for record in page:
        print(f"  {record['name']}")
```

Each `page` is a `QueryResult` that supports iteration, `len()`, and `.to_dataframe()`.

> [!IMPORTANT]
> `execute_pages()` is one-shot. Do not iterate the returned iterator more than once.

`client.records.list_pages()` is a simpler streaming alternative for queries that use a raw OData filter string:

```python
for page_num, page in enumerate(
    client.records.list_pages(
        "account",
        filter="statecode eq 0",
        select=["name"],
        orderby=["name asc"],
    )
):
    print(f"Page {page_num + 1}: {len(page)} records")
    for record in page:
        print(record["name"])
```

> [!NOTE]
> The deprecated `execute(by_page=True)` and `execute(by_page=False)` parameters emit a `UserWarning`. Replace `execute(by_page=True)` with `execute_pages()`, and plain `execute(by_page=False)` with `execute()`.

## Count matching records

Call `.count()` on the builder to include a total count with the query. Use `len()` on the returned `QueryResult` to read it:

```python
from PowerPlatform.Dataverse.models import col

results = (client.query.builder("account")
           .where(col("statecode") == 0)
           .count()
           .execute())
print(len(results))
```

You can also request a count through `client.records.list()`:

```python
results = client.records.list("account", filter="statecode eq 0", count=True)
print(len(results))
```

> [!NOTE]
> `QueryResult` is iterable and sized — `len(results)` returns the number of records fetched. There is no separate `.total_count` property. Because the client auto-paginates, `len(results)` reflects every matching record retrieved across all pages.

## Execute FetchXML queries

`client.query.fetchxml()` accepts a FetchXML string and returns an inert query object. No network request is made until you call `.execute()` or `.execute_pages()`:

```python
xml = """
<fetch>
  <entity name="account">
    <attribute name="name"/>
    <attribute name="revenue"/>
    <filter>
      <condition attribute="statecode" operator="eq" value="0"/>
    </filter>
  </entity>
</fetch>
"""

# Eager — collect all pages into one QueryResult
result = client.query.fetchxml(xml).execute()
df = result.to_dataframe()

# Streaming — process one page at a time
for page_num, page in enumerate(client.query.fetchxml(xml).execute_pages()):
    print(f"Page {page_num + 1}: {len(page)} records")
    for record in page:
        print(record["name"])
```

> [!IMPORTANT]
> The FetchXML string, once URL-encoded, must not exceed 32,768 characters. Queries with many attributes or conditions are the most common way to reach this limit. If you reach the limit, simplify the query by reducing the number of attributes and conditions.

> [!TIP]
> Control the page size for a FetchXML query with the `count` attribute on the `<fetch>` element — for example, `<fetch count="200">`.

## Execute SQL queries

`client.query.sql()` executes a read-only SQL SELECT statement and returns a list of records:

```python
# Basic query
rows = client.query.sql(
    "SELECT TOP 10 accountid, name FROM account WHERE statecode = 0"
)
for row in rows:
    print(row["name"])

# JOIN with aggregation
rows = client.query.sql(
    "SELECT a.name, COUNT(c.contactid) AS cnt "
    "FROM account a "
    "JOIN contact c ON a.accountid = c.parentcustomerid "
    "GROUP BY a.name"
)
```

### Supported SQL syntax

The SQL interface supports the following T-SQL subset:

| Feature | Supported syntax |
|---|---|
| Select | `SELECT`, `SELECT DISTINCT`, `SELECT TOP N` (0–5000) |
| Joins | `INNER JOIN`, `LEFT JOIN` (multi-table) |
| Filtering | `WHERE` with `=`, `!=`, `>`, `<`, `>=`, `<=`, `LIKE`, `IN`, `NOT IN`, `IS NULL`, `IS NOT NULL`, `BETWEEN`, `AND`, `OR`, nested parentheses |
| Grouping and aggregation | `GROUP BY`, `COUNT(*)`, `SUM()`, `AVG()`, `MIN()`, `MAX()` |
| Sorting and paging | `ORDER BY [ASC\|DESC]`, `OFFSET n ROWS FETCH NEXT m ROWS ONLY` |

The following are **not** supported: `SELECT *`, subqueries, CTEs, `HAVING`, `UNION`, `RIGHT JOIN`, `FULL JOIN`, `CROSS JOIN`, `CASE`, `COALESCE`, window functions, string/date/math functions, and any write statement (`INSERT`, `UPDATE`, `DELETE`).

> [!NOTE]
> SQL queries are read-only. For writes, use `client.records` methods.

To get SQL results directly as a pandas DataFrame, see [Use pandas DataFrames with Dataverse records](dataframe-operations.md).

## Discover table columns and navigation properties

Before writing a query, you may need to look up the exact column names or navigation property names for a table. The `client.query` namespace provides two helpers for this.

### Discover columns for SQL queries

`client.query.sql_columns()` returns the available columns for a table as a list of dicts, which you can use to build dynamic queries:

```python
cols = client.query.sql_columns("account")
for c in cols:
    print(f"{c['name']:30s} {c['type']:20s} pk={c['is_pk']}")

# Use discovered column names in a SQL query
col_names = [c["name"] for c in cols[:5]]
rows = client.query.sql(f"SELECT TOP 10 {', '.join(col_names)} FROM account")
```

Each dict contains the following keys:

| Key | Description |
|---|---|
| `name` | Column logical name (use in SQL and `select=`) |
| `type` | Dataverse attribute type |
| `is_pk` | `True` if this is the primary key column |
| `is_name` | `True` if this is the primary name column |
| `label` | Display name |

By default, system columns are excluded. Pass `include_system=True` to include them.

### Discover navigation properties for expand

`client.query.odata_expands()` returns the navigation properties available for a table, including the exact names needed for `.expand()`:

```python
expands = client.query.odata_expands("contact")
for e in expands:
    print(f"expand={e['nav_property']}  -> {e['target_table']}")
```

Each dict contains the following keys: `nav_property`, `target_table`, `target_entity_set`, `lookup_attribute`, and `relationship`. Pass `e['nav_property']` directly to `ExpandOption()`.

## Related resources

- [Create, read, update, and delete Dataverse records](crud-records.md)
- [Use pandas DataFrames with Dataverse records](dataframe-operations.md)
- [Send multiple operations in a single Dataverse request](batch-operations.md)
- [Use the async Dataverse client](async-client.md)
- [Handle errors and enable HTTP diagnostics](error-handling-diagnostics.md)