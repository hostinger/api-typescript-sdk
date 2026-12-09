# HostingV1BackupsBackupRestoreStepResource

Step of a website or WordPress backup restore.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | ID of the restore step | [default to undefined]
**snapshot_name** | **string** | Name of the restored backup part | [default to undefined]
**domain** | **string** | Domain of the restored website, &#x60;null&#x60; when the step has none | [default to undefined]
**paths** | **Array&lt;string&gt;** | Restored files and directories, each the account username followed by the path inside the home directory; &#x60;null&#x60; when the step restored no files or the paths were not recorded | [default to undefined]
**database_name** | **string** | Restored database, &#x60;null&#x60; when the step has no database | [default to undefined]
**type** | **string** | What the step restores | [default to undefined]
**status** | **string** | &#x60;processing&#x60; while the step runs, then &#x60;completed&#x60; or &#x60;failed&#x60; | [default to undefined]
**error** | **string** | Why the step failed, &#x60;null&#x60; when it did not fail or no reason was recorded | [default to undefined]
**error_code** | **string** | Machine-readable reason of &#x60;error&#x60;, &#x60;null&#x60; when &#x60;error&#x60; is &#x60;null&#x60; | [default to undefined]
**created_at** | **string** | When the step was started | [default to undefined]
**completed_at** | **string** | When the step finished, &#x60;null&#x60; while it is processing | [default to undefined]

## Example

```typescript
import { HostingV1BackupsBackupRestoreStepResource } from '@hostinger/sdk';

const instance: HostingV1BackupsBackupRestoreStepResource = {
    id,
    snapshot_name,
    domain,
    paths,
    database_name,
    type,
    status,
    error,
    error_code,
    created_at,
    completed_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
