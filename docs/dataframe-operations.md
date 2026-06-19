---
title: Use pandas DataFrames with Dataverse records
description: Learn how to query, create, update, and delete Dataverse records using pandas DataFrames and the client.dataframe namespace in the Dataverse SDK for Python.
ms.topic: how-to
ms.date: 06/17/2026
---

# Use pandas DataFrames with Dataverse records

The `client.dataframe` namespace lets you move data between Microsoft Dataverse and pandas DataFrames without manually iterating over dictionaries. You can query records directly into a DataFrame, write a DataFrame back to Dataverse as new or updated records, delete records by passing a Series of GUIDs, and run SQL queries that return a DataFrame.

Use this namespace when your application already works with pandas — for example, when loading Dataverse data for analysis, transforming it, and writing results back.

## Prerequisites

- Python 3.10 or later.
- The `PowerPlatform-Dataverse-Client` package installed (`pip install PowerPlatform-Dataverse-Client`). pandas 2.0 or later is installed automatically as a dependency.
- A configured `DataverseClient` instance. For authentication and setup details, see the [Dataverse SDK for Python overview](overview.md).

## Query records into a DataFrame

The recommended way to get Dataverse records as a DataFrame is to build a query with `client.query.builder`, call `.execute()`, and then call `.to_dataframe()` on the result.

```python
from PowerPlatform.Dataverse.models.filters import col

# Query active accounts into a single DataFrame
df = (client.query.builder("account")
      .select("name", "telephone1")
      .where(col("statecode") == 0)
      .execute()
      .to_dataframe())
print(f"Found {len(df)} accounts")

# Limit results for large tables
df = client.query.builder("account").select("name").top(100).execute().to_dataframe()
```

For full details on building queries — including filters, ordering, paging, and FetchXML — see [Query Dataverse records](query-data.md).

> [!NOTE]
> `QueryBuilder.to_dataframe()` is deprecated. Always call `.execute()` first, then `.to_dataframe()` on the result.
>
> `client.dataframe.get()` is also deprecated. Use the `client.query.builder(...).execute().to_dataframe()` pattern shown above instead.

## Create records from a DataFrame

Pass a DataFrame to `client.dataframe.create`. Each row becomes one new record. The method returns a pandas Series of the newly assigned GUIDs, aligned with the input DataFrame's index.

```python
import pandas as pd

new_accounts = pd.DataFrame([
    {"name": "Contoso", "telephone1": "555-0100"},
    {"name": "Fabrikam", "telephone1": "555-0200"},
])

# Assign the returned GUIDs back to the DataFrame for later use
new_accounts["accountid"] = client.dataframe.create("account", new_accounts)
```

> [!TIP]
> All rows are submitted in a single request. For very large DataFrames, consider splitting into smaller batches to avoid request timeouts.

Every row must contain at least one non-null value. A row where every field is `NaN` or `None` raises a `ValueError`.

## Update records from a DataFrame

Pass a DataFrame of changes to `client.dataframe.update`. Use `id_column` to specify which column holds the record GUIDs.

```python
new_accounts["telephone1"] = ["555-0199", "555-0299"]
client.dataframe.update("account", new_accounts, id_column="accountid")
```

By default, columns whose values are `NaN` or `None` are skipped — the corresponding Dataverse field is left unchanged. Rows where every non-ID field is `NaN` or `None` are silently skipped. If all rows are skipped, no request is sent.

> [!TIP]
> All rows are submitted in a single request. For very large DataFrames, consider splitting into smaller batches to avoid request timeouts.

## Clear fields with clear_nulls

To actively clear a Dataverse field (set it to null), pass `clear_nulls=True`. With this option, `NaN` and `None` values are sent as explicit nulls rather than being skipped.

```python
# Clear the websiteurl field for one record
df = pd.DataFrame([{"accountid": new_accounts["accountid"].iloc[0], "websiteurl": None}])
client.dataframe.update("account", df, id_column="accountid", clear_nulls=True)
```

> [!IMPORTANT]
> Use `clear_nulls=True` only when you intentionally want to erase field values. With the default `clear_nulls=False`, any `NaN` or `None` values in the DataFrame are ignored and the existing Dataverse data is preserved.

## Delete records from a Series

Pass a pandas Series of GUIDs to `client.dataframe.delete`. When the Series contains multiple IDs, a bulk delete operation is used by default and the method returns a job identifier string. When the Series contains a single ID, the method returns `None`.

```python
# Delete all records whose IDs are in the Series
job_id = client.dataframe.delete("account", new_accounts["accountid"])
```

To delete records one at a time instead of using the bulk operation, pass `use_bulk_delete=False`:

```python
client.dataframe.delete("account", new_accounts["accountid"], use_bulk_delete=False)
```

> [!NOTE]
> The bulk delete job runs asynchronously in Dataverse. When `use_bulk_delete=False`, each record is deleted individually.

## Run SQL queries into a DataFrame

`client.dataframe.sql` executes a read-only SQL SELECT statement and returns all matching rows as a DataFrame. SQL queries support JOINs, aggregates, and GROUP BY.

```python
# Simple SELECT
df = client.dataframe.sql(
    "SELECT name, revenue FROM account ORDER BY revenue DESC"
)

# JOIN with aggregate
df = client.dataframe.sql(
    "SELECT a.name, COUNT(c.contactid) as contacts "
    "FROM account a "
    "JOIN contact c ON a.accountid = c.parentcustomerid "
    "GROUP BY a.name"
)
```

When no rows match, an empty DataFrame is returned.

> [!NOTE]
> SQL queries are read-only. Use `client.dataframe.create`, `client.dataframe.update`, or `client.dataframe.delete` to write data back to Dataverse.

## Related resources

- [Query Dataverse records](query-data.md) — full QueryBuilder reference including filters, ordering, paging, and FetchXML
- [Create, read, update, and delete Dataverse records](crud-records.md)
- [Send multiple operations in a single Dataverse request](batch-operations.md)
- [Use the async Dataverse client](async-client.md)
- [Handle errors and enable HTTP diagnostics](error-handling-diagnostics.md)