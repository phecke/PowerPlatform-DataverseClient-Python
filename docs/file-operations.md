---
title: Upload files to Dataverse file columns
description: Learn how to upload local files to Microsoft Dataverse file columns using the Python SDK files namespace, including automatic column creation and upload mode selection.
ms.topic: how-to
ms.date: 06/17/2026
---
# Upload files to Dataverse file columns

The `client.files` namespace lets you upload a local file to a file column on any Dataverse record. A single method call, `client.files.upload`, handles the transfer and automatically picks the right strategy based on file size: a single-request upload for files under 128 MB, and a chunked streaming upload for files 128 MB and larger.

Use `client.files.upload` when you need to attach binary content — such as a PDF contract, a scanned image, or a data export — to a specific record in Dataverse.

## Prerequisites

Before uploading a file, ensure you have the following:

- The `PowerPlatform-Dataverse-Client` package installed (`pip install PowerPlatform-Dataverse-Client`).
- A `DataverseClient` instance connected to your Dataverse environment. See [Dataverse SDK for Python overview](overview.md) for setup details.
- The GUID of the record you want to attach the file to.
- A local path to the file you intend to upload.

## Upload a file to a record

Call `client.files.upload` with the table name, the record GUID, the file column name, and the local file path. The method returns `None` on success and raises an exception if the upload fails.

```python
client.files.upload(
    "account",
    account_id,
    "new_Document",
    "/path/to/contract.pdf",
)
```

The filename stored in Dataverse is taken from the basename of the `path` argument — in this example, `contract.pdf`.

### Specify a MIME type

If you omit `mime_type`, the SDK stores the file with the content type `application/octet-stream`. To associate a more specific type, pass `mime_type` explicitly:

```python
client.files.upload(
    "account",
    account_id,
    "new_Contract",
    "/path/to/contract.pdf",
    mime_type="application/pdf",
)
```

### Control the upload mode

The `mode` parameter controls how the SDK transfers the file:

| Mode | Behavior |
|------|----------|
| `"auto"` (default) | Selects `"small"` for files under 128 MB, or `"chunk"` for files 128 MB and larger. |
| `"small"` | Sends the entire file in a single request. Raises a `ValueError` if the file exceeds 128 MB. |
| `"chunk"` | Streams the file in segments. Use for large files or to force chunked transfer regardless of size. |

To force a specific mode:

```python
# Force chunked transfer for a large file
client.files.upload(
    "email",
    email_id,
    "new_Attachment",
    "/path/to/large_file.zip",
    mode="chunk",
)
```

### Overwrite an existing file

By default, `client.files.upload` only succeeds if the file column is currently empty. If the column already contains a file, the upload raises an `HttpError`. To replace an existing file, set `if_none_match=False`:

```python
client.files.upload(
    "account",
    account_id,
    "new_Document",
    "/path/to/updated_contract.pdf",
    if_none_match=False,
)
```

### Use the async client

`AsyncDataverseClient` exposes the same `files` namespace. Use `await` inside an async function:

```python
await client.files.upload(
    "account",
    account_id,
    "new_Document",
    "/path/to/contract.pdf",
    mime_type="application/pdf",
)
```

For async setup and patterns, see [Use the async Dataverse client](async-client.md).

## Automatic file column creation

If the file column you specify does not exist on the table, `client.files.upload` creates it automatically as a `file` type column before performing the upload.

> [!NOTE]
> Custom column names must include your environment's customization prefix (for example, `new_Document` rather than `Document`). See [Manage Dataverse tables programmatically](table-management.md) for more about customization prefixes.

> [!IMPORTANT]
> After creating a new file column, the SDK waits for the column to become available before uploading. If this wait times out, a `RuntimeError` is raised.

## File size limits

File uploads are subject to Dataverse file size restrictions. The default maximum is 128 MB per file.

If you attempt to upload a file larger than 128 MB using `mode="small"`, the SDK raises a `ValueError`. Use `mode="chunk"` or the default `mode="auto"` for files at or above 128 MB.

For more information about Dataverse file column configuration, see [Use file column data in Microsoft Dataverse](https://learn.microsoft.com/power-apps/developer/data-platform/file-column-data).

## Related resources

- [Dataverse SDK for Python overview](overview.md)
- [Manage Dataverse tables programmatically](table-management.md)
- [Handle errors and enable HTTP diagnostics](error-handling-diagnostics.md)
- [Use the async Dataverse client](async-client.md)
- [Use file column data in Microsoft Dataverse](https://learn.microsoft.com/power-apps/developer/data-platform/file-column-data)