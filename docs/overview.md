---
title: Dataverse SDK for Python overview
description: Learn what the Dataverse SDK for Python does, how its namespaces map to Dataverse operations, and how to install and authenticate the client.
ms.topic: overview
ms.date: 06/17/2026
---

# What is the Dataverse SDK for Python?

The Dataverse SDK for Python (`PowerPlatform-Dataverse-Client`) is a Python client library that provides a unified interface for working with Microsoft Dataverse. It wraps the Dataverse Web API behind six operation namespaces on a `DataverseClient` object so you can create, query, and manage data without writing raw HTTP or OData yourself.

The library targets Python engineers who need to build applications that read and write Dataverse data — whether that means simple record CRUD, bulk data loads, SQL analytics, table schema management, pandas-based data pipelines, or grouped batch requests. A full async counterpart, `AsyncDataverseClient`, is available for applications built on async frameworks.

## Key capabilities

**Record operations** let you create, retrieve, update, delete, list, and upsert records individually or in bulk. Bulk calls automatically route to Dataverse's native bulk API actions (`CreateMultiple`, `UpdateMultiple`, `UpsertMultiple`, `BulkDelete`) for maximum performance and transactional integrity.

**Querying** offers three styles. The **QueryBuilder** is the recommended approach: a fluent, type-safe API that builds OData filters through composable `col()` expressions and method chaining. For analytics workloads, you can write read-only SQL with support for JOINs, aggregates, GROUP BY, DISTINCT, and OFFSET FETCH pagination. FetchXML is also supported.

**Table and relationship management** lets you create, inspect, and delete custom tables and columns programmatically, and define one-to-many and many-to-many relationships between tables.

**File operations** upload files to Dataverse file columns, with automatic chunking to handle large files.

**pandas integration** wraps all CRUD operations behind a `dataframe` namespace that accepts DataFrames and Series as input and returns DataFrames and Series as output. SQL queries can also be returned directly as a DataFrame.

**Batch requests** let you send multiple record, metadata, and query operations in a single call. Operations inside a *changeset* are transactional — they all succeed or all roll back together.

**Async support** mirrors every sync operation under `AsyncDataverseClient`, with the same namespaces, method signatures, and return types as the sync client.

**Error handling** surfaces a structured exception hierarchy rooted at `DataverseError`, with specific subclasses for input validation failures, metadata problems, SQL parse errors, and API error responses.

**HTTP diagnostics logging** can be enabled to capture all requests and responses to a log file, with sensitive headers such as `Authorization` automatically redacted.

## Client namespaces

All operations are accessed through named namespaces on the client object. The following table maps each namespace to the work it covers.

| Namespace | What you use it for |
|-----------|---------------------|
| `client.records` | Create, retrieve, update, delete, list, and upsert records; fetch related records with expand; request formatted annotation values |
| `client.query` | Build type-safe queries with QueryBuilder; run read-only SQL queries; run FetchXML queries; discover navigation properties and column metadata |
| `client.tables` | Create, inspect, and delete custom tables and columns; manage alternate keys; create one-to-many and many-to-many relationships |
| `client.files` | Upload files to Dataverse file columns |
| `client.dataframe` | pandas wrappers for create, update, delete, and SQL — accepts DataFrames and Series, returns DataFrames and Series |
| `client.batch` | Assemble and send multiple record, table, query, and DataFrame operations in a single request; wrap operations in transactional changesets |

Use the client as a context manager to ensure connections are released automatically:

```python
from azure.identity import InteractiveBrowserCredential
from PowerPlatform.Dataverse.client import DataverseClient

credential = InteractiveBrowserCredential()

with DataverseClient("https://yourorg.crm.dynamics.com", credential) as client:
    contact_id = client.records.create("contact", {"firstname": "John", "lastname": "Doe"})
    contact = client.records.retrieve("contact", contact_id, select=["firstname", "lastname"])
    print(f"Created: {contact['firstname']} {contact['lastname']}")
    client.records.delete("contact", contact_id)
# Connection pool released automatically
```

> [!NOTE]
> Custom table and column names must include a customization prefix value (for example, `new_MyTable` rather than `MyTable`). Standard Dataverse system tables such as `account` and `contact` do not require a prefix.

## Authentication model

The client accepts any Azure Identity [`TokenCredential`](https://learn.microsoft.com/python/api/azure-core/azure.core.credentials.tokencredential) implementation. During development, interactive or CLI-based credentials are convenient. In production, use a service principal credential for unattended access.

```python
from azure.identity import (
    InteractiveBrowserCredential,   # Development: opens a browser login window
    AzureCliCredential,             # Development: uses an active 'az login' session
    ClientSecretCredential,         # Production: service principal with a client secret
    CertificateCredential,          # Production: service principal with a certificate
)
from PowerPlatform.Dataverse.client import DataverseClient

# Development
credential = InteractiveBrowserCredential()

# Production (service principal)
# credential = ClientSecretCredential(
#     tenant_id="...",
#     client_id="...",
#     client_secret="...",   # Store in Key Vault or an environment variable
# )

client = DataverseClient("https://yourorg.crm.dynamics.com", credential)
```

> [!IMPORTANT]
> To use `ClientSecretCredential` or `CertificateCredential`, you must first register an app in Microsoft Entra ID and grant it access to your Dataverse environment as an application user. See [Use OAuth authentication with Microsoft Dataverse](https://learn.microsoft.com/power-apps/developer/data-platform/authenticate-oauth) for the full setup procedure, including app registration, granting Dataverse permissions, and admin consent.

For a complete reference of all credential types provided by the Azure Identity library, see [Azure Identity client library for Python](https://learn.microsoft.com/python/api/overview/azure/identity-readme).

## Package installation

The SDK requires Python 3.10 or later.

Install the base package from PyPI:

```bash
pip install PowerPlatform-Dataverse-Client
```

To use `AsyncDataverseClient`, install the async extra:

```bash
pip install "PowerPlatform-Dataverse-Client[async]"
```

To migrate code written against earlier beta versions of the SDK, install the migration extra and run the `dataverse-migrate` command against your scripts to automatically rewrite deprecated API calls:

```bash
pip install "PowerPlatform-Dataverse-Client[migration]"
dataverse-migrate path/to/your/scripts/
```

> [!NOTE]
> The base package includes pandas as a dependency, so `client.dataframe` is available without any additional extras.

## Next steps

For comprehensive background on Microsoft Dataverse and related technologies, see the following resources:

- [Microsoft Dataverse developer guide](https://learn.microsoft.com/power-apps/developer/data-platform/)
- [Dataverse Web API reference](https://learn.microsoft.com/power-apps/developer/data-platform/webapi/overview)
- [Azure Identity client library for Python](https://learn.microsoft.com/python/api/overview/azure/identity-readme)
- [Power Platform developer documentation](https://learn.microsoft.com/power-platform/developer/)