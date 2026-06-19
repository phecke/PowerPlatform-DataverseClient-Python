---
title: Send multiple operations in a single Dataverse request
description: Learn how to use the Dataverse SDK for Python batch namespace to group record, table, SQL, and DataFrame operations into a single HTTP request with optional transactional changesets.
ms.topic: how-to
ms.date: 06/17/2026
---

# Send multiple operations in a single Dataverse request

The `client.batch` namespace lets you group multiple Dataverse operations — record writes, reads, table metadata changes, SQL queries, and DataFrame operations — into a single HTTP request. Each operation in the batch executes in the order it was added, and you receive one response entry per operation when the request completes.

Use batch requests when you want to reduce the number of HTTP round trips to Dataverse, or when you need a group of record writes to succeed or fail together as an atomic unit.

## Prerequisites

Before using batch operations, ensure you have:

- The `PowerPlatform-Dataverse-Client` package installed (`pip install PowerPlatform-Dataverse-Client`).
- A `DataverseClient` instance connected to your Dataverse environment. For setup instructions, see [Dataverse SDK for Python overview](overview.md).
- For DataFrame operations: pandas installed. The `dataframe` namespace on a batch request accepts `pandas.DataFrame` and `pandas.Series` inputs directly.

## Build and execute a batch request

All batch operations begin by calling `client.batch.new()` to create a batch request builder. You then add operations through the `records`, `tables`, `query`, and `dataframe` sub-namespaces on the batch object, and finish by calling `execute()`.

```python
batch = client.batch.new()

# Add a single-record create
batch.records.create("account", {"name": "Contoso"})

# Add a bulk create (list of dicts = one batch item using CreateMultiple)
batch.records.create("account", [{"name": "Fabrikam"}, {"name": "Woodgrove"}])

# Add an update and a delete
batch.records.update("account", account_id, {"telephone1": "555-0100"})
batch.records.delete("account", old_id)

result = batch.execute()

for item in result.responses:
    if item.is_success:
        print(f"[OK] {item.status_code} entity_id={item.entity_id}")
    else:
        print(f"[ERR] {item.status_code}: {item.error_message}")
```

`batch.execute()` sends all queued operations in a single request and returns a `BatchResult`. Each entry in `result.responses` maps to one HTTP operation in submission order. Some operations — such as `batch.tables.add_columns()` with multiple columns — expand to one HTTP request per column, and each produces a separate entry in `result.responses`.

## Include record reads in a batch

You can include read operations alongside writes. Use `batch.records.retrieve()` for a single record and `batch.records.list()` for a filtered, single-page collection.

```python
batch = client.batch.new()

# Retrieve a single record with optional field selection and expand
batch.records.retrieve(
    "account",
    account_id,
    select=["name", "statuscode"],
    expand=["primarycontactid"],
)

# List multiple records — single page, no pagination
batch.records.list(
    "account",
    filter="statecode eq 0",
    select=["name"],
    orderby=["name asc"],
    top=50,
)

result = batch.execute()
```

> [!NOTE]
> Pagination is not supported in batch requests. Use the `top` parameter to bound the size of list results.

The response body for each read is available in `item.data` after execute. For `retrieve`, `item.data` contains the record fields. For `list`, `item.data` is a dict with a `"value"` key containing a list of records.

## Use a transactional changeset

A changeset groups single-record write operations so they all succeed or all roll back together. Use `batch.changeset()` as a context manager and add operations through `cs.records`.

```python
batch = client.batch.new()

with batch.changeset() as cs:
    cs.records.create("lead", {"firstname": "Ada", "lastname": "Lovelace"})
    cs.records.create("contact", {"firstname": "Ada"})

result = batch.execute()

if result.has_errors:
    print("Changeset rolled back")
else:
    print(f"{len(result.entity_ids)} records created atomically")
```

A changeset supports `cs.records.create()`, `cs.records.update()`, and `cs.records.delete()`. Read operations (`retrieve`, `list`) are not allowed inside a changeset.

You can mix changesets and standalone operations in the same batch. All items execute sequentially in the order they were added.

## Reference entity IDs within a changeset

When you create a record inside a changeset, `cs.records.create()` returns a content-ID reference string such as `"$1"`. You can use this reference in the same changeset to link the new record to subsequent operations — without waiting for a server response.

```python
batch = client.batch.new()

with batch.changeset() as cs:
    lead_ref = cs.records.create("lead", {"firstname": "Ada", "lastname": "Lovelace"})
    contact_ref = cs.records.create("contact", {"firstname": "Ada"})

    # Bind the new lead and contact to the new account using content-ID references
    cs.records.create("account", {
        "name": "Babbage & Co.",
        "originatingleadid@odata.bind": lead_ref,
        "primarycontactid@odata.bind": contact_ref,
    })

    # Update the contact using its content-ID reference as the record ID
    cs.records.update("contact", contact_ref, {"lastname": "Lovelace"})

result = batch.execute()
```

Assign the return value of `cs.records.create()` to a variable and use it as:

- The value of an `@odata.bind` field to associate the new record with another record in the same changeset.
- The `record_id` argument to `cs.records.update()` or `cs.records.delete()` to act on the newly created record before receiving its GUID.

## Include table metadata operations in a batch

The `batch.tables` namespace mirrors `client.tables` and accepts the same operations: `create`, `get`, `list`, `add_columns`, `remove_columns`, and `delete`.

```python
batch = client.batch.new()

batch.tables.create("new_Product", {"new_Price": "decimal", "new_InStock": "bool"})
batch.tables.add_columns("new_Product", {"new_Rating": "int"})
batch.tables.get("new_Product")
batch.tables.list()

result = batch.execute()
print([(r.status_code, r.is_success) for r in result.responses])
```

> [!NOTE]
> `batch.tables.delete()`, `batch.tables.add_columns()`, and `batch.tables.remove_columns()` require a metadata lookup at execute time to resolve the table's identifier. This lookup happens transparently. If the table or column is not found, `execute()` raises `MetadataError` before the batch is sent.

`batch.tables.add_columns()` and `batch.tables.remove_columns()` each produce one response entry per column in `result.responses`.

> [!NOTE]
> The duplicate-table check that `client.tables.create()` performs is skipped in batch mode. If the table already exists, the server returns an error in the corresponding response entry.

## Include SQL queries in a batch

Use `batch.query.sql()` to add a read-only SQL SELECT query to the batch.

```python
batch = client.batch.new()
batch.query.sql("SELECT TOP 5 accountid, name FROM account ORDER BY name")

result = batch.execute()
if result.responses and result.responses[0].is_success:
    rows = result.responses[0].data.get("value", [])
    for row in rows:
        print(row.get("name"))
```

SQL queries in a batch are read-only. For details on supported SQL syntax, see [Query Dataverse records](query-data.md).

## Use DataFrames in a batch

The `batch.dataframe` namespace accepts pandas `DataFrame` and `Series` inputs and converts them to record operations before enqueueing on the batch.

```python
import pandas as pd

batch = client.batch.new()

# Create records from a DataFrame — each row becomes a record
df = pd.DataFrame([{"name": "Contoso"}, {"name": "Fabrikam"}])
batch.dataframe.create("account", df)

# Update records — id_column identifies the column that holds record GUIDs
updates = pd.DataFrame([
    {"accountid": id1, "telephone1": "555-0100"},
    {"accountid": id2, "telephone1": "555-0200"},
])
batch.dataframe.update("account", updates, id_column="accountid")

# Delete records from a Series of GUIDs
batch.dataframe.delete("account", pd.Series([id1, id2]))

result = batch.execute()
```

By default, `batch.dataframe.update()` skips `NaN`/`None` values. To send `null` and explicitly clear a field, pass `clear_nulls=True`.

By default, `batch.dataframe.delete()` uses the `BulkDelete` action when deleting multiple records. Pass `use_bulk_delete=False` to delete records individually instead.

For more on DataFrame operations with Dataverse, see [Use pandas DataFrames with Dataverse records](dataframe-operations.md).

## Handle batch responses

`batch.execute()` returns a `BatchResult`. The following table describes its properties.

| Property | Description |
|---|---|
| `responses` | All response objects in submission order. |
| `succeeded` | Subset of `responses` with 2xx status codes. |
| `failed` | Subset of `responses` with non-2xx status codes. |
| `has_errors` | `True` when at least one response has a non-2xx status code. |
| `entity_ids` | GUIDs extracted from the `OData-EntityId` header of successful responses. |

Each response object exposes:

| Property | Description |
|---|---|
| `status_code` | HTTP status code for this operation. |
| `is_success` | `True` when `status_code` is 2xx. |
| `entity_id` | GUID for single-record create responses that include an `OData-EntityId` header. |
| `data` | Parsed JSON response body, for retrieve, list, and query responses. |
| `error_message` | Error message when the operation failed. |
| `error_code` | Service error code when the operation failed. |

Different operations return different response shapes:

- **Single-record create** — status 204, `entity_id` populated from the `OData-EntityId` response header.
- **Bulk create or upsert** — status 200, IDs available in `item.data["Ids"]`.
- **SQL query or list** — status 200, rows available in `item.data["value"]`.
- **Delete or metadata write** — status 204, no body data.

```python
for i, resp in enumerate(result.responses):
    if not resp.is_success:
        print(f"Op {i}: failed {resp.status_code}: {resp.error_message}")
        continue

    if resp.entity_id:
        print(f"Op {i}: created {resp.entity_id}")
    elif resp.data and "Ids" in resp.data:
        print(f"Op {i}: bulk created {len(resp.data['Ids'])} records")
    elif resp.data and "value" in resp.data:
        print(f"Op {i}: query returned {len(resp.data['value'])} rows")
    else:
        print(f"Op {i}: completed with {resp.status_code}")
```

> [!NOTE]
> `result.entity_ids` collects only GUIDs from the `OData-EntityId` header. Bulk create and upsert responses do not include that header — access those IDs through `resp.data["Ids"]` on the individual response object.

## Continue on error

By default, Dataverse stops at the first operation that fails on the server and returns that error in the response. Pass `continue_on_error=True` to `execute()` to request that Dataverse attempt all operations even when one fails.

```python
result = batch.execute(continue_on_error=True)
print(f"Succeeded: {len(result.succeeded)}, Failed: {len(result.failed)}")
for item in result.failed:
    print(f"[ERR] {item.status_code}: {item.error_message}")
```

> [!IMPORTANT]
> `continue_on_error=True` only affects how Dataverse handles per-operation failures on the server. Client-side errors raised before the batch is sent — such as `ValidationError` (for example, exceeding the 1000-operation limit) or `MetadataError` from metadata pre-resolution for `tables.delete`, `tables.add_columns`, or `tables.remove_columns` — are still raised as exceptions and must be handled with `try`/`except`.

## Batch operation limits

The maximum number of HTTP operations per batch is **1000**. If the resolved operation count exceeds this limit when `execute()` is called, a `ValidationError` is raised before the request is sent.

Some operations expand to more than one HTTP request. `batch.tables.add_columns()` and `batch.tables.remove_columns()` each resolve to one request per column. Plan your batches accordingly when adding or removing many columns.

For information on error types raised by the SDK, see [Handle errors and enable HTTP diagnostics](error-handling-diagnostics.md).

> [!TIP]
> The async client supports the same batch namespace with identical method signatures. Use `await batch.execute()` and `async with batch.changeset() as cs:` in async code. For details, see [Use the async Dataverse client](async-client.md).

## Related resources

- [Dataverse SDK for Python overview](overview.md)
- [Create, read, update, and delete Dataverse records](crud-records.md)
- [Bulk create, update, delete, and upsert records](bulk-upsert-records.md)
- [Query Dataverse records](query-data.md)
- [Use pandas DataFrames with Dataverse records](dataframe-operations.md)
- [Manage Dataverse tables programmatically](table-management.md)
- [Use the async Dataverse client](async-client.md)
- [Handle errors and enable HTTP diagnostics](error-handling-diagnostics.md)
- [Complete batch example on GitHub](https://github.com/microsoft/PowerPlatform-DataverseClient-Python/blob/main/examples/advanced/batch.py)