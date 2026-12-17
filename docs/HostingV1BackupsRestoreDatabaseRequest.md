# HostingV1BackupsRestoreDatabaseRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_id** | **string** | &#x60;archive_id&#x60; of a &#x60;databases&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; | [default to undefined]
**snapshot_id** | **string** | &#x60;snapshot_id&#x60; of the same &#x60;databases&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; | [default to undefined]
**database_name** | **string** | Database stored in the snapshot: the snapshot &#x60;name&#x60; up to its first dot, e.g. &#x60;u123456789_wordpress&#x60; for &#x60;u123456789_wordpress.20261104194506.sql.gz&#x60; | [default to undefined]

## Example

```typescript
import { HostingV1BackupsRestoreDatabaseRequest } from '@hostinger/sdk';

const instance: HostingV1BackupsRestoreDatabaseRequest = {
    archive_id,
    snapshot_id,
    database_name,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
