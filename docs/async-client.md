---
title: Use the async Dataverse client
description: Learn how to use AsyncDataverseClient in async Python applications to interact with Microsoft Dataverse without blocking the event loop.
ms.topic: how-to
ms.date: 06/17/2026
---
# Use the async Dataverse client

`AsyncDataverseClient` lets you interact with Microsoft Dataverse from async Python applications. It exposes the same namespaces as the synchronous client — `records`, `query`, `tables`, `files`, `dataframe`, and `batch` — with the same method signatures and return types. The differences are that each operation is awaited, large result sets are iterated with `async for`, and the client lifecycle is managed with `async with` or `await client.aclose()`.

Use `AsyncDataverseClient` when your application already runs in an async context and you want to make Dataverse calls without blocking other work.

## Prerequisites

Before using the async client, ensure you have the following:

- Python 3.10 or later
- The `PowerPlatform-Dataverse-Client` package installed with the `async` extra (see [Install the async extra](#install-the-async-extra))
- A Dataverse environment URL (for example, `https://yourorg.crm.dynamics.com`)
- An async Azure Identity credential that implements `AsyncTokenCredential`, such as `DefaultAzureCredential` from the `azure-identity` package

## Install the async extra

The async client depends on `aiohttp`, which ships as an optional extra. Install it alongside the base package:

```bash
pip install "PowerPlatform-Dataverse-Client[async]"
```

## Connect and authenticate

Import `AsyncDataverseClient` from `PowerPlatform.Dataverse.aio` and use both the credential and the client as async context managers. Entering the `async with` block creates an `aiohttp.ClientSession` for HTTP connection pooling, with TCP and TLS reuse across all operations in the block. Resources are released automatically when the block exits.

```python
import asyncio
from azure.identity.aio import DefaultAzureCredential
from PowerPlatform.Dataverse.aio import AsyncDataverseClient

async def main():
    async with DefaultAzureCredential() as credential:
        async with AsyncDataverseClient("https://yourorg.crm.dynamics.com", credential) as client:
            contact_id = await client.records.create("contact", {"firstname": "John", "lastname": "Doe"})
            contact = await client.records.retrieve("contact", contact_id, select=["firstname", "lastname"])
            print(f"Created: {contact['firstname']} {contact['lastname']}")
            await client.records.delete("contact", contact_id)

asyncio.run(main())
```

> [!IMPORTANT]
> All code that uses `await` must be inside an `async def` function. Placing `await` at module level causes a `SyntaxError`.

> [!NOTE]
> The client initializes its internal connection on the first API call. Constructing the `AsyncDataverseClient` object does not make a network request.

## Perform async CRUD operations

All record operations are available on `client.records` and must be awaited. For full details on operation semantics, see [Create, read, update, and delete Dataverse records](crud-records.md).

### Create records

Pass a single dictionary to create one record and receive its GUID. Pass a list of dictionaries to create multiple records via the `CreateMultiple` action and receive a list of GUIDs.

```python
# Create one record — returns a GUID string
account_id = await client.records.create("account", {"name": "Contoso Ltd"})

# Create multiple records — returns a list of GUID strings
ids = await client.records.create("account", [
    {"name": "Contoso Ltd"},
    {"name": "Fabrikam Inc"},
])
```

### Retrieve a record

`retrieve` returns the record, or `None` if the record does not exist (HTTP 404).

```python
record = await client.records.retrieve(
    "account", account_id,
    select=["name", "telephone1"],
)
if record is not None:
    print(record["name"])
```

### Update records

Pass a single GUID and a changes dictionary for a single-record update. Pass a list of GUIDs with a single dictionary to apply the same change to all records (broadcast), or a list of GUIDs with a matching list of dictionaries for per-record changes (paired).

```python
# Single update
await client.records.update("account", account_id, {"telephone1": "555-0100"})

# Broadcast — apply the same change to multiple records
await client.records.update("account", [id1, id2], {"statecode": 1})

# Paired — apply a different change to each record
await client.records.update(
    "account",
    [id1, id2],
    [{"name": "Name A"}, {"name": "Name B"}],
)
```

### Delete records

Pass a single GUID to delete one record. Pass a list of GUIDs to trigger a bulk delete, which returns the async job ID. To delete records one at a time instead, pass `use_bulk_delete=False`, which returns `None`.

```python
# Delete one record
await client.records.delete("account", account_id)

# Bulk delete — returns a job ID string
job_id = await client.records.delete("account", [id1, id2, id3])

# Sequential delete — returns None
await client.records.delete("account", [id1, id2, id3], use_bulk_delete=False)
```

For bulk operation patterns, see [Bulk create, update, delete, and upsert records](bulk-upsert-records.md).

## Run async queries with QueryBuilder

Use `client.query.builder()` to build a query with a fluent chain of filter, select, and order methods, then `await` the call to `.execute()` to collect all matching records.

```python
from PowerPlatform.Dataverse.models.filters import col

result = await (
    client.query.builder("account")
    .select("name", "telephone1")
    .where(col("statecode") == 0)
    .order_by("revenue", descending=True)
    .top(10)
    .execute()
)
for record in result:
    print(record["name"])
```

To run a read-only SQL query instead, use `client.query.sql()`:

```python
rows = await client.query.sql("SELECT TOP 10 name FROM account ORDER BY name")
for row in rows:
    print(row["name"])
```

For the full set of query options including FetchXML and SQL syntax details, see [Query Dataverse records](query-data.md).

## Stream pages asynchronously

When working with large result sets, use `async for` to process records one page at a time instead of loading all results into memory at once.

### Stream pages from a table

`client.records.list_pages()` is an async generator that yields one page of records per iteration:

```python
async for page in client.records.list_pages(
    "account",
    filter="statecode eq 0",
    orderby=["name asc"],
    page_size=200,
):
    for record in page:
        print(record["name"])
```

### Stream pages from the query builder

The query builder's `.execute_pages()` method returns the same async iterator pattern:

```python
async for page in (
    client.query.builder("account")
    .select("name")
    .page_size(500)
    .execute_pages()
):
    for record in page:
        print(record["name"])
```

> [!NOTE]
> The async generator is one-shot — do not iterate the same generator object more than once.

## Execute async batch operations with changesets

Use `client.batch.new()` to build a batch request, add operations through its `records`, `tables`, `query`, and `dataframe` namespaces, then `await batch.execute()` to submit everything in a single request.

```python
# Simple batch — two creates submitted together
batch = client.batch.new()
batch.records.create("account", {"name": "Alpha"})
batch.records.create("account", {"name": "Beta"})
result = await batch.execute()
print(f"Created {len(result.entity_ids)} records")
```

To make a group of write operations atomic, wrap them in `async with batch.changeset() as cs:`. All operations in a changeset succeed together or are all rolled back.

```python
# Atomic changeset — create a contact and link it to an account
batch = client.batch.new()
async with batch.changeset() as cs:
    ref = cs.records.create("contact", {"firstname": "Alice"})
    cs.records.update("account", account_id, {"primarycontactid@odata.bind": ref})
result = await batch.execute()
```

> [!NOTE]
> A single batch request supports a maximum of 1000 HTTP operations.

By default, Dataverse stops processing at the first failed operation. Pass `continue_on_error=True` to `batch.execute()` to attempt all operations regardless of earlier failures.

For the full batch reference, see [Send multiple operations in a single Dataverse request](batch-operations.md).

## Close the client without a context manager

If you cannot use `async with`, call `await client.aclose()` explicitly — for example, in a `finally` block. Calling `aclose()` more than once is safe. After the client is closed, any further operation raises `RuntimeError`.

```python
client = AsyncDataverseClient("https://yourorg.crm.dynamics.com", credential)
try:
    account_id = await client.records.create("account", {"name": "Contoso Ltd"})
finally:
    await client.aclose()
```

> [!NOTE]
> When not using `async with`, the client creates its HTTP session lazily on the first API call. Using `async with` is recommended because it establishes the session upfront and enables HTTP connection pooling across all operations in the block.

### Handle async network errors

Low-level network failures from the async client surface as `aiohttp.ClientError`, and timeouts surface as `asyncio.TimeoutError`. Catch these alongside `DataverseError` subclasses to handle the full range of errors your async application may encounter.

## Related resources

- [Dataverse SDK for Python overview](overview.md)
- [Create, read, update, and delete Dataverse records](crud-records.md)
- [Query Dataverse records](query-data.md)
- [Send multiple operations in a single Dataverse request](batch-operations.md)