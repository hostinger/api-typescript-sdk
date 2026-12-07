# HostingV1JobsJobResource

State of a queued operation, such as a WordPress core update or a maintenance mode change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Job ID (UUID) returned when the operation was started | [default to undefined]
**operation_name** | **string** | Operation the job performs, such as &#x60;wordpress.core.update&#x60; or &#x60;wordpress.maintenance.enable&#x60;. More operations may be added. | [default to undefined]
**status** | **string** | &#x60;queued&#x60; until the job starts, then &#x60;running&#x60;. &#x60;succeeded&#x60; and &#x60;failed&#x60; are final. | [default to undefined]
**error** | [**HostingV1JobsJobResourceError**](HostingV1JobsJobResourceError.md) |  | [default to undefined]
**created_at** | **string** | When the operation was started | [default to undefined]
**updated_at** | **string** | When the status last changed | [default to undefined]

## Example

```typescript
import { HostingV1JobsJobResource } from '@hostinger/sdk';

const instance: HostingV1JobsJobResource = {
    id,
    operation_name,
    status,
    error,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
