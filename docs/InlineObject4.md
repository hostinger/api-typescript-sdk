# InlineObject4


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**message** | **string** | Message of the error | [default to undefined]
**job_id** | **string** | Job ID (UUID) of the job that is already queued or running | [default to undefined]
**correlation_id** | **string** | Request correlation ID | [optional] [default to undefined]

## Example

```typescript
import { InlineObject4 } from '@hostinger/sdk';

const instance: InlineObject4 = {
    message,
    job_id,
    correlation_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
