# ManagedAppsV1BackupBackupResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | Backup ID | [optional] [default to undefined]
**type** | **string** |  | [optional] [default to undefined]
**state** | **string** | Only &#x60;completed&#x60; backups can be restored | [optional] [default to undefined]
**size** | **number** | Size of the backed up disk in bytes, once completed | [optional] [default to undefined]
**created_at** | **string** | When the backup was queued | [optional] [default to undefined]
**completed_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1BackupBackupResource } from '@hostinger/sdk';

const instance: ManagedAppsV1BackupBackupResource = {
    id,
    type,
    state,
    size,
    created_at,
    completed_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
