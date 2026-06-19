---
title: Create table relationships
description: Learn how to create, retrieve, list, and delete one-to-many and many-to-many relationships between Dataverse tables using the Dataverse SDK for Python.
ms.topic: how-to
ms.date: 06/17/2026
---

# Create table relationships

The Dataverse SDK for Python lets you define relationships between tables directly from your code. Relationships control how records in one table associate with records in another, and they determine the cascade behavior when parent records are deleted, assigned, or otherwise acted upon. Using the `client.tables` namespace you can create one-to-many and many-to-many relationships, add lookup fields to existing tables, inspect relationship metadata, and remove relationships you no longer need.

This article covers the full lifecycle of relationship management: creating relationships, retrieving and listing them, and deleting them.

## Prerequisites

Before you begin:

- Python 3.10 or later is installed.
- The `PowerPlatform-Dataverse-Client` package is installed (`pip install PowerPlatform-Dataverse-Client`).
- You have a `DataverseClient` instance. For setup, see [Dataverse SDK for Python overview](overview.md).
- Custom table and column schema names must include a customization prefix (for example, `new_`).

## Create a one-to-many relationship

A one-to-many relationship links a parent table (the "one" side) to a child table (the "many" side) and adds a lookup field to the child table. Creating this relationship requires two metadata objects: a `LookupAttributeMetadata` that defines the lookup field, and an `OneToManyRelationshipMetadata` that defines the relationship itself.

1. Import the required models and constants:

   ```python
   from PowerPlatform.Dataverse.models import (
       CascadeConfiguration,
       Label,
       LocalizedLabel,
       LookupAttributeMetadata,
       OneToManyRelationshipMetadata,
   )
   from PowerPlatform.Dataverse.common.constants import CASCADE_BEHAVIOR_REMOVE_LINK
   ```

2. Define the lookup field that will appear on the child table:

   ```python
   lookup = LookupAttributeMetadata(
       schema_name="new_DepartmentId",
       display_name=Label(
           localized_labels=[LocalizedLabel(label="Department", language_code=1033)]
       ),
   )
   ```

3. Define the relationship, naming the parent table (`referenced_entity`), the child table (`referencing_entity`), and the attribute on the parent table that the relationship references — typically its primary key (`referenced_attribute`):

   ```python
   relationship = OneToManyRelationshipMetadata(
       schema_name="new_Department_Employee",
       referenced_entity="new_department",   # Parent table (the "one" side)
       referencing_entity="new_employee",    # Child table (the "many" side)
       referenced_attribute="new_departmentid",
       cascade_configuration=CascadeConfiguration(
           delete=CASCADE_BEHAVIOR_REMOVE_LINK,
       ),
   )
   ```

4. Create the relationship:

   ```python
   result = client.tables.create_one_to_many_relationship(lookup, relationship)
   print(f"Created lookup field: {result.lookup_schema_name}")
   print(f"Relationship ID: {result.relationship_id}")
   ```

The method returns a `RelationshipInfo` object with the following fields:

| Field | Description |
|---|---|
| `relationship_id` | GUID of the relationship metadata. |
| `relationship_schema_name` | Schema name of the relationship. |
| `relationship_type` | `"one_to_many"` for this operation. |
| `lookup_schema_name` | Schema name of the lookup field created on the child table. |
| `referenced_entity` | Logical name of the parent table. |
| `referencing_entity` | Logical name of the child table. |

### Configure cascade behavior

`CascadeConfiguration` controls what happens to child records when an action is performed on the parent record. The following values are valid for each cascade property (`assign`, `delete`, `merge`, `reparent`, `share`, `unshare`):

| Value | Behavior |
|---|---|
| `"Cascade"` | Perform the action on all associated child records. |
| `"NoCascade"` | Do not apply the action to any child records. |
| `"RemoveLink"` | Remove the lookup field value on all child records when the parent record is deleted. |
| `"Restrict"` | Prevent the parent record from being deleted when child records exist. |

Default values: `delete` defaults to `"RemoveLink"`, all other properties default to `"NoCascade"`.

You can import the constants to use the string values directly:

```python
from PowerPlatform.Dataverse.common.constants import (
    CASCADE_BEHAVIOR_CASCADE,
    CASCADE_BEHAVIOR_NO_CASCADE,
    CASCADE_BEHAVIOR_REMOVE_LINK,
    CASCADE_BEHAVIOR_RESTRICT,
)
```

## Create a many-to-many relationship

A many-to-many relationship connects two tables so that records on each side can be associated with multiple records on the other side. An intersect table is created automatically to store these associations. Use `ManyToManyRelationshipMetadata` and `create_many_to_many_relationship`.

```python
from PowerPlatform.Dataverse.models import ManyToManyRelationshipMetadata

m2m_relationship = ManyToManyRelationshipMetadata(
    schema_name="new_employee_project",
    entity1_logical_name="new_employee",
    entity2_logical_name="new_project",
)

result = client.tables.create_many_to_many_relationship(m2m_relationship)
print(f"Created M:N relationship: {result.relationship_schema_name}")
print(f"Relationship ID: {result.relationship_id}")
```

The returned `RelationshipInfo` contains `relationship_id`, `relationship_schema_name`, `relationship_type` (`"many_to_many"`), `entity1_logical_name`, and `entity2_logical_name`.

> [!NOTE]
> If you do not supply an `intersect_entity_name`, the intersect table uses the relationship's `schema_name` as its name.

## Create a lookup field with a convenience method

For the common case of adding a single lookup field to an existing table, `create_lookup_field` wraps the full relationship creation in a simpler call that does not require constructing metadata objects manually.

```python
result = client.tables.create_lookup_field(
    referencing_table="new_order",     # Child table that gets the lookup field
    lookup_field_name="new_AccountId",
    referenced_table="account",        # Parent table being referenced
    display_name="Account",
    required=True,
    cascade_delete="RemoveLink",
)
print(f"Created lookup: {result.lookup_schema_name}")
print(f"Relationship: {result.relationship_schema_name}")
```

The optional parameters are:

| Parameter | Default | Description |
|---|---|---|
| `display_name` | Referenced table name | Display name shown for the lookup field. |
| `description` | None | Optional description for the lookup field. |
| `required` | `False` | Whether the lookup field is required. |
| `cascade_delete` | `"RemoveLink"` | Delete cascade behavior: `"RemoveLink"`, `"Cascade"`, or `"Restrict"`. |
| `language_code` | `1033` | Language code (LCID) for generated labels. |
| `solution` | None | Solution unique name to associate the relationship with. |

## Retrieve a relationship

To read the metadata for a specific relationship, pass its schema name to `get_relationship`. The method returns a `RelationshipInfo` object, or `None` if no relationship with that schema name exists.

```python
rel = client.tables.get_relationship("new_Department_Employee")
if rel:
    print(f"Schema name: {rel.relationship_schema_name}")
    print(f"Type: {rel.relationship_type}")
    print(f"Referenced entity: {rel.referenced_entity}")
    print(f"Referencing entity: {rel.referencing_entity}")
else:
    print("Relationship not found")
```

## List all relationships

`list_relationships` returns raw metadata for every relationship in your Dataverse environment as a list of dictionaries. Use `filter` to narrow by criteria or `select` to reduce the fields returned.

```python
# List all relationships
rels = client.tables.list_relationships()
for rel in rels:
    print(f"{rel['SchemaName']} ({rel.get('RelationshipType')})")

# Filter to one-to-many relationships only
one_to_many = client.tables.list_relationships(
    filter="RelationshipType eq Microsoft.Dynamics.CRM.RelationshipType'OneToManyRelationship'"
)

# Return only specific fields
rels = client.tables.list_relationships(
    select=["SchemaName", "ReferencedEntity", "ReferencingEntity"]
)
```

> [!NOTE]
> On environments with many tables and relationships, this call can be slow. Pass `select` to limit the fields returned and reduce response size.

## List relationships for a specific table

`list_table_relationships` returns the one-to-many, many-to-one, and many-to-many relationships associated with a given table, combined into a single list.

```python
account_rels = client.tables.list_table_relationships("account")
for rel in account_rels:
    print(f"{rel['SchemaName']} -> {rel.get('@odata.type')}")
```

`list_table_relationships` raises a `MetadataError` if the specified table does not exist.

## Delete a relationship

Pass the `relationship_id` GUID returned when you created the relationship to `delete_relationship`.

```python
client.tables.delete_relationship(result.relationship_id)
```

> [!IMPORTANT]
> Deleting a one-to-many relationship also removes the associated lookup field from the child table. This operation is irreversible. Relationships must be deleted before the tables they connect can be deleted.