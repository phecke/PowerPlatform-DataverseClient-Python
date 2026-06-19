---
title: Create, read, update, and delete Dataverse records
description: Learn how to use the Dataverse SDK for Python to create, retrieve, update, and delete records in Microsoft Dataverse using the client.records namespace.
ms.topic: how-to
ms.date: 06/17/2026
---

# Create, read, update, and delete Dataverse records

The `client.records` namespace is the primary interface for record-level operations in the Dataverse SDK for Python. With it, you can create a record and receive its GUID, retrieve a single record by GUID, modify columns on an existing record, and delete records you no longer need — with concise, Pythonic calls.

This article focuses on single-record operations. For creating or updating many records in a single call, see [Bulk create, update, delete, and upsert records](bulk-upsert-records.md).

## Prerequisites

The following items are required before running any of the examples in this article.

- Python 3.10 or later.
- The package installed:

  ```bash
  pip install PowerPlatform-Dataverse-Client
  ```

- A Microsoft Dataverse environment and an application with permission to access it. To register an application and configure access, see [Use OAuth authentication with Microsoft Dataverse](https://learn.microsoft.com/power-apps/developer/data-platform/authenticate-oauth).

- A configured credential from the `azure-identity` package. For interactive development, use `InteractiveBrowserCredential` for browser-based authentication, or `AzureCliCredential` if already signed in via `az login`. For unattended production use, supply a `ClientSecretCredential` or `CertificateCredential` with an app registration. See [Azure Identity client library for Python](https://learn.microsoft.com/python/api/overview/azure/identity-readme) for the full list of credential types.

  ```python
  from azure.identity import ClientSecretCredential

  # Development alternatives: InteractiveBrowserCredential() or AzureCliCredential()
  credential = ClientSecretCredential(
      tenant_id="<your-tenant-id>",
      client_id="<your-client-id>",
      client_secret="<your-client-secret>",
  )
  ```

The examples in this article assume a `DataverseClient` context manager, which handles connection cleanup automatically:

```python
from PowerPlatform.Dataverse.client import DataverseClient

with DataverseClient("https://yourorg.crm.dynamics.com", credential) as client:
    # All examples below run inside this block
    ...
```

## Create a record

Use `client.records.create` to add a new record to a Dataverse table. Pass the table schema name and a dictionary that maps column schema names to values. The method returns the new record's GUID as a string.

```python
account_id = client.records.create("account", {"name": "Contoso Ltd"})
print(f"Created: {account_id}")
```

You can create records in any table, including standard Dataverse tables such as `contact`:

```python
contact_id = client.records.create(
    "contact",
    {"firstname": "John", "lastname": "Doe"},
)
```

> [!NOTE]
> When working with custom tables and columns, include the customization prefix value in every schema name — for example, `"new_MyTestTable"` and `"new_MyColumn"`, not `"MyTestTable"` or `"MyColumn"`. This applies to all `client.records` operations.

> [!NOTE]
> To create several records in a single call, pass a list of dictionaries. `client.records.create` returns a list of GUIDs in that case. For details, see [Bulk create, update, delete, and upsert records](bulk-upsert-records.md).

## Retrieve a record

Use `client.records.retrieve` to fetch a single record by its GUID. The method returns a dictionary-like `Record` object, or `None` if no record with that GUID exists.

```python
account = client.records.retrieve("account", account_id)
if account is not None:
    print(account["name"])
```

To request specific columns only, supply a `select` list of column schema names:

```python
contact = client.records.retrieve(
    "contact",
    contact_id,
    select=["firstname", "lastname"],
)
if contact is not None:
    print(f"{contact['firstname']} {contact['lastname']}")
```

> [!NOTE]
> `client.records.get()` is deprecated and emits a `DeprecationWarning`. Use `client.records.retrieve` for single-record lookups by GUID, and `client.records.list` for queries that filter across multiple records.

## Retrieve a record with expand

Pass one or more navigation property names in the `expand` parameter to include related records in the same request. Navigation property names are case-sensitive and must match the names defined in your Dataverse table metadata.

```python
account = client.records.retrieve(
    "account",
    account_id,
    select=["name"],
    expand=["primarycontactid"],
)

if account is not None:
    contact = account.get("primarycontactid") or {}
    print(f"Primary contact: {contact.get('fullname')}")
```

> [!TIP]
> To discover the navigation property names available on a table, call `client.query.odata_expands("account")`, which returns navigation property metadata for that table.

## Update a record

Use `client.records.update` to modify an existing record. Pass the table name, the record GUID, and a dictionary of the columns to change.

```python
client.records.update("account", account_id, {"telephone1": "555-0199"})
```

> [!NOTE]
> To update multiple records at once — either applying the same changes to all records or applying different changes per record — see [Bulk create, update, delete, and upsert records](bulk-upsert-records.md).

## Delete a record

Use `client.records.delete` to remove a record from Dataverse. Pass the table name and the record GUID.

```python
client.records.delete("contact", contact_id)
```

> [!NOTE]
> To delete multiple records in a single call, pass a list of GUIDs. See [Bulk create, update, delete, and upsert records](bulk-upsert-records.md) for details.

## Request formatted values and OData annotations

By default, `client.records.retrieve` and `client.records.list` return raw column values. To also receive display labels alongside raw values — for example, the localized text label for a choice column — pass `include_annotations` with the annotation name you want. The SDK adds the annotation value to the record as a key with an `@` suffix.

**Retrieve a single record with formatted values:**

```python
record = client.records.retrieve(
    "account",
    account_id,
    select=["name", "statuscode"],
    include_annotations="OData.Community.Display.V1.FormattedValue",
)
if record:
    print(record.get("statuscode@OData.Community.Display.V1.FormattedValue"))
```

**List multiple records with formatted values:**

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

To request all available annotations at once, pass `"*"` as the annotation value:

```python
record = client.records.retrieve(
    "account",
    account_id,
    include_annotations="*",
)
```

## Related resources

- [Bulk create, update, delete, and upsert records](bulk-upsert-records.md)