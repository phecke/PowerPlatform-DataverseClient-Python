---
title: Bulk create, update, delete, and upsert records
description: Learn how to process multiple Dataverse records efficiently using bulk operations and alternate-key upsert in the Dataverse SDK for Python.
ms.topic: how-to
ms.date: 06/17/2026
---

# Bulk create, update, delete, and upsert records

When you need to create, update, or delete many records at once, or create-or-update records by a business key rather than a GUID, the Dataverse SDK for Python provides two complementary patterns: bulk operations and upsert.

**Bulk operations** let you pass lists to `records.create()`, `records.update()`, and `records.delete()`. The SDK automatically uses Dataverse's native `CreateMultiple`, `UpdateMultiple`, and `BulkDelete` operations for maximum performance and transactional integrity.

**Upsert** lets you create or update records identified by an alternate key — a column or set of columns that uniquely identifies a record in your domain — rather than by a Dataverse-generated GUID. When you call `records.upsert()`, Dataverse looks up the record by that key: if it exists the record is updated, otherwise a new record is created. The SDK automatically uses the `UpsertMultiple` operation when you provide more than one item.

## Prerequisites

- Python 3.10 or later
- `PowerPlatform-Dataverse-Client` installed (`pip install PowerPlatform-Dataverse-Client`)
- An authenticated `DataverseClient` instance

## Bulk create records

Pass a list of record dictionaries to `records.create()` for automatic bulk processing. The call returns a list of GUIDs for the created records, which you can pass directly to subsequent bulk update or delete calls.

```python
payloads = [
    {"name": "Company A"},
    {"name": "Company B"},
    {"name": "Company C"},
]
ids = client.records.create("account", payloads)
```

## Bulk update records

Pass a list of GUIDs and a dictionary of fields to change to `records.update()`. The same field values are applied to every record in the list.

```python
client.records.update("account", ids, {"exchangerate": 1})
```

> [!NOTE]
> The dictionary you supply is broadcast to all records in the list — every record in `ids` receives the same field values.

## Bulk delete records

Pass a list of GUIDs to `records.delete()` and set `use_bulk_delete=True` to use the native bulk delete operation.

```python
client.records.delete("account", ids, use_bulk_delete=True)
```

## Upsert records with alternate keys

Upsert lets you create or update a record using a business key instead of a primary GUID. You provide an `alternate_key` dictionary that identifies the record and a `record` dictionary containing the fields to write. If the alternate key matches an existing record, that record is updated; if no match is found, a new record is created.

### Set up an alternate key

Before you can upsert, the target table must have an alternate key configured in Dataverse. You can define alternate keys in the Power Apps maker portal under **Table** > **Keys**, or programmatically using `client.tables.create_alternate_key()`.

The following example creates an alternate key on the `accountnumber` column of the `account` table:

```python
key = client.tables.create_alternate_key(
    "account",
    "account_accountnumber_ak",
    ["accountnumber"],
    display_name="Account Number",
)
print(f"Created key {key.schema_name} ({key.metadata_id}), status={key.status}")
```

After creation, the key's status transitions from `Pending` to `Active`. You can poll the status before issuing upsert requests:

```python
for k in client.tables.get_alternate_keys("account"):
    if k.schema_name == "account_accountnumber_ak":
        print(f"{k.schema_name}: {k.status}")
```

> [!IMPORTANT]
> Without a configured alternate key, Dataverse rejects upsert requests with a 400 error. Checking the key status right after creation is useful because the transition from `Pending` to `Active` is not immediate.

### Upsert a single record

Import `UpsertItem` from `PowerPlatform.Dataverse.models` and pass a single-element list to `records.upsert()`:

```python
from PowerPlatform.Dataverse.models import UpsertItem

client.records.upsert("account", [
    UpsertItem(
        alternate_key={"accountnumber": "ACC-001"},
        record={"name": "Contoso Ltd", "telephone1": "555-0100"},
    )
])
```

A single-item list sends one PATCH request to Dataverse.

### Upsert multiple records

Pass more than one `UpsertItem` in the list. The SDK automatically uses the `UpsertMultiple` bulk action when the list contains multiple items:

```python
client.records.upsert("account", [
    UpsertItem(
        alternate_key={"accountnumber": "ACC-001"},
        record={"name": "Contoso Ltd"},
    ),
    UpsertItem(
        alternate_key={"accountnumber": "ACC-002"},
        record={"name": "Fabrikam Inc"},
    ),
])
```

### Use composite alternate keys

A composite alternate key identifies a record by more than one column. Supply all key column names and their values in the `alternate_key` dictionary:

```python
client.records.upsert("account", [
    UpsertItem(
        alternate_key={"accountnumber": "ACC-001", "address1_postalcode": "98052"},
        record={"name": "Contoso Ltd"},
    )
])
```

### Use plain dictionaries instead of UpsertItem

If you prefer not to import `UpsertItem`, you can pass plain dictionaries with `alternate_key` and `record` keys:

```python
client.records.upsert("account", [
    {
        "alternate_key": {"accountnumber": "ACC-001"},
        "record": {"name": "Contoso Ltd"},
    }
])
```