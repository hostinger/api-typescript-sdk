# HostingV1BackupsBackupSnapshotResource

One snapshot of an account backup: the files of the account or one database.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_id** | **string** | ID of the backup the snapshot belongs to; pass it with &#x60;snapshot_id&#x60; to restore from the snapshot | [default to undefined]
**snapshot_id** | **string** | ID of the snapshot within its backup; pass it with &#x60;archive_id&#x60; to restore from the snapshot | [default to undefined]
**name** | **string** | Snapshot file name. For a &#x60;databases&#x60; snapshot it starts with the database name. | [default to undefined]
**type** | **string** | What the snapshot holds: &#x60;files&#x60; (the files of the account) or &#x60;databases&#x60; (one database) | [default to undefined]
**origin** | **string** | Whether the backup of the snapshot was made on schedule or requested manually | [default to undefined]
**created_at** | **string** | When the snapshot was taken | [default to undefined]
**size_bytes** | **number** | Size of the data the snapshot was taken from, in bytes; &#x60;null&#x60; when it is zero or not known | [default to undefined]

## Example

```typescript
import { HostingV1BackupsBackupSnapshotResource } from '@hostinger/sdk';

const instance: HostingV1BackupsBackupSnapshotResource = {
    archive_id,
    snapshot_id,
    name,
    type,
    origin,
    created_at,
    size_bytes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
