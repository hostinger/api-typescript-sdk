# EcommerceV1WebhookWebhookDeliveryAttemptResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**attempt_number** | **number** |  | [default to undefined]
**status_code** | **number** | Receiver HTTP status; null without a receiver response. | [default to undefined]
**duration_ms** | **number** |  | [default to undefined]
**response_body** | **string** | First 2048 bytes of the receiver response; null when absent or after payload expiry. | [default to undefined]
**error** | **string** | Null when the receiver answered 2xx; otherwise the failure code. | [default to undefined]
**created_at** | **string** |  | [default to undefined]

## Example

```typescript
import { EcommerceV1WebhookWebhookDeliveryAttemptResource } from '@hostinger/sdk';

const instance: EcommerceV1WebhookWebhookDeliveryAttemptResource = {
    id,
    attempt_number,
    status_code,
    duration_ms,
    response_body,
    error,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
