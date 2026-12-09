# InlineObject3


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** | Message of the error | [default to undefined]
**backup_request_id** | **string** | ID (UUID) of the backup request that is already pending | [default to undefined]
**correlation_id** | **string** | Request correlation ID | [optional] [default to undefined]

## Example

```typescript
import { InlineObject3 } from '@hostinger/sdk';

const instance: InlineObject3 = {
    message,
    backup_request_id,
    correlation_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
