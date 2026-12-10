# HorizonsV1WebsitesWebsiteBackupResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The backup ID, a 64-character hex string, to pass as &#x60;backup_id&#x60; to the &#x60;Start website download&#x60; tool | [default to undefined]
**created_at** | **string** | When the backup was taken | [default to undefined]
**size_bytes** | **number** | Size of the backed up files in bytes, not of the downloaded archive, or null when unknown | [default to undefined]

## Example

```typescript
import { HorizonsV1WebsitesWebsiteBackupResource } from '@hostinger/sdk';

const instance: HorizonsV1WebsitesWebsiteBackupResource = {
    id,
    created_at,
    size_bytes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
