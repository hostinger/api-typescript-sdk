# HostingV1BackupsRestoreFilesRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_id** | **string** | &#x60;archive_id&#x60; of a &#x60;files&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; | [default to undefined]
**snapshot_id** | **string** | &#x60;snapshot_id&#x60; of the same &#x60;files&#x60; snapshot, as returned by &#x60;List backup snapshots&#x60; | [default to undefined]
**paths** | **Array&lt;string&gt;** | Files and directories to restore. Each path starts with the account username followed by &#x60;/&#x60;, directories end with &#x60;/&#x60;, and no path contains &#x60;..&#x60;. | [default to undefined]

## Example

```typescript
import { HostingV1BackupsRestoreFilesRequest } from '@hostinger/sdk';

const instance: HostingV1BackupsRestoreFilesRequest = {
    archive_id,
    snapshot_id,
    paths,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
