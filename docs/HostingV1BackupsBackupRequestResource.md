# HostingV1BackupsBackupRequestResource

Backup operation running in the background.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Backup request ID (UUID), as returned when the backup was requested | [default to undefined]
**type** | **string** | &#x60;create&#x60; for a backup of the account, such as one requested through this API; &#x60;download_prepare&#x60; for a backup being prepared for download in hPanel. | [default to undefined]
**status** | **string** | &#x60;pending&#x60; while the operation runs, then &#x60;completed&#x60; or &#x60;failed&#x60; | [default to undefined]
**created_at** | **string** | When the backup operation was requested | [default to undefined]
**updated_at** | **string** | When the status last changed | [default to undefined]
**error** | **string** | Why the operation failed, &#x60;null&#x60; unless the status is &#x60;failed&#x60; | [default to undefined]
**archive_id** | **string** | ID of the created backup, &#x60;null&#x60; until a &#x60;create&#x60; request is &#x60;completed&#x60; | [default to undefined]
**snapshot_id** | **string** | ID of the backup part being prepared for download, &#x60;null&#x60; unless the type is &#x60;download_prepare&#x60; | [default to undefined]

## Example

```typescript
import { HostingV1BackupsBackupRequestResource } from '@hostinger/sdk';

const instance: HostingV1BackupsBackupRequestResource = {
    id,
    type,
    status,
    created_at,
    updated_at,
    error,
    archive_id,
    snapshot_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
