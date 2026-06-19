---
title: Manage Dataverse tables programmatically
description: Learn how to create, inspect, modify, and delete custom Dataverse tables and columns using the Python SDK's client.tables namespace.
ms.topic: how-to
ms.date: 06/17/2026
---
# Manage Dataverse tables programmatically

The `client.tables` namespace lets you automate custom table lifecycle management: create tables with typed columns, inspect existing metadata, add or remove columns, list and filter tables and columns, and delete tables you no longer need.

## Prerequisites

The following are required before using the table management operations in this article.

- Python 3.10 or later and the `PowerPlatform-Dataverse-Client` package installed (`pip install PowerPlatform-Dataverse-Client`).
- A `DataverseClient` instance connected to your Dataverse environment. See the [SDK overview](overview.md) for authentication setup and connection details.
- Permissions in your Dataverse environment to create, modify, and delete tables.
- **All custom table and column names must include a customization prefix value**, such as `new_`. For example, use `"new_Product"` rather than `"Product"`. See [Table definitions in Microsoft Dataverse](https://learn.microsoft.com/power-apps/developer/data-platform/entity-metadata) for background on customization prefixes.

## Create a custom table

`client.tables.create()` creates a new custom table and its initial set of columns in one call. Pass the table schema name (with customization prefix) and a dictionary that maps each column schema name to its type.

```python
with DataverseClient("https://yourorg.crm.dynamics.com", credential) as client:
    table_info = client.tables.create("new_Product", {
        "new_Code": "string",
        "new_Description": "memo",
        "new_Price": "decimal",
        "new_Active": "bool",
    })

    print(table_info.schema_name)       # new_Product
    print(table_info.logical_name)      # new_product
    print(table_info.entity_set_name)   # new_products
    print(table_info.columns_created)   # ['new_Code', 'new_Description', ...]
```

`create()` returns a `TableInfo` object. You can access its properties directly (for example, `table_info.schema_name`) or use legacy dict-key notation (for example, `table_info["table_schema_name"]`) for backward compatibility.

## Create a table with a custom primary column and solution assignment

By default the primary name column is named `"{prefix}_Name"`. To specify a different name, pass `primary_column`. To add the new table to a specific solution, pass `solution`. You can also supply a human-readable `display_name`.

```python
table_info = client.tables.create(
    "new_Product",
    columns={
        "new_Code": "string",
        "new_Price": "decimal",
    },
    primary_column="new_ProductName",  # custom primary column name
    solution="MySolution",             # add to this solution
    display_name="Product",            # optional human-readable name
)
```

## Retrieve table information

`client.tables.get()` returns metadata for a single table, or `None` if the table does not exist. This is useful for existence checks before creating or deleting a table.

```python
info = client.tables.get("new_Product")
if info:
    print(f"Logical name: {info['table_logical_name']}")
    print(f"Entity set:   {info['entity_set_name']}")
else:
    print("Table not found")
```

## List all tables

`client.tables.list()` returns a list of dictionaries, one per non-private table in the environment. Use the optional `filter` and `select` parameters to narrow the results.

```python
# List every non-private table
tables = client.tables.list()
for table in tables:
    print(table["LogicalName"])

# List only custom tables whose schema names start with "new_"
custom_tables = client.tables.list(
    filter="startswith(SchemaName, 'new_')"
)

# Return only specific properties
tables = client.tables.list(
    select=["LogicalName", "SchemaName", "EntitySetName"]
)
```

Property names in `filter` and `select` must use the PascalCase names from the Dataverse `EntityDefinitions` metadata (for example, `"LogicalName"`, `"SchemaName"`).

## Add columns to an existing table

`client.tables.add_columns()` adds one or more columns to a table that already exists. All column names must include the customization prefix.

```python
created = client.tables.add_columns(
    "new_Product",
    {
        "new_Category": "string",
        "new_Rating": "int",
    },
)
print(created)  # ['new_Category', 'new_Rating']
```

The method returns the list of column schema names that were created.

## Remove columns from a table

`client.tables.remove_columns()` removes one or more columns. Pass either a single column name or a list.

```python
# Remove a single column
client.tables.remove_columns("new_Product", "new_Category")

# Remove multiple columns at once
client.tables.remove_columns("new_Product", ["new_Category", "new_Rating"])
```

The method returns the list of column schema names that were removed.

## List and filter table columns

`client.tables.list_columns()` returns all attribute (column) definitions for a table as a list of raw metadata dictionaries. Use `select` to request only the properties you need and `filter` to narrow by type or other attribute properties.

```python
# List all columns on a table
columns = client.tables.list_columns("account")
for col in columns:
    print(f"{col['LogicalName']} ({col.get('AttributeType')})")

# Request only specific metadata properties
columns = client.tables.list_columns(
    "account",
    select=["LogicalName", "SchemaName", "AttributeType"],
)

# Filter to only string columns
columns = client.tables.list_columns(
    "account",
    filter="AttributeType eq 'String'",
)
```

Property names in `filter` and `select` must use PascalCase attribute metadata names (for example, `"LogicalName"`, `"AttributeType"`).

## Delete a table

`client.tables.delete()` permanently removes a custom table and all of its records.

```python
client.tables.delete("new_Product")
```

> [!IMPORTANT]
> Deleting a table removes the table definition and all records it contains. This operation cannot be undone.

## Supported column types

The following type strings are accepted by `create()` and `add_columns()`.

| Type | Accepted aliases |
|------|-----------------|
| `string` | `text` |
| `memo` | `multiline` |
| `int` | `integer` |
| `decimal` | `money` |
| `float` | `double` |
| `bool` | `boolean` |
| `datetime` | `date` |
| `file` | — |

For option set columns, pass an `Enum` subclass directly as the column type value instead of a string. The SDK uses the class members to define the option set values.

```python
from enum import IntEnum

class Priority(IntEnum):
    LOW = 1
    MEDIUM = 2
    HIGH = 3

table_info = client.tables.create("new_Task", {
    "new_Title": "string",
    "new_Priority": Priority,
})
```