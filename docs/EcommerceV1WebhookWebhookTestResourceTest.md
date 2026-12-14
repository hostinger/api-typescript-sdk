# EcommerceV1WebhookWebhookTestResourceTest

The test result. HTTP 200 means the test ran, not that the receiver accepted it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_id** | **string** | Test event ID (&#x60;msg_test_&#x60; prefix); equal to the &#x60;webhook-id&#x60; header. | [default to undefined]
**event_type** | **string** |  | [default to undefined]
**status_code** | **number** | Receiver HTTP status; null without a receiver response. | [default to undefined]
**duration_ms** | **number** |  | [default to undefined]
**response_body** | **string** | First 2048 bytes of the receiver response; null without a receiver response. | [default to undefined]
**error** | **string** | Null only when the receiver answered 2xx. &#x60;receiver_http_&lt;status&gt;&#x60;: the receiver answered with that non-2xx status; &#x60;invocation_http_504&#x60; usually means it did not answer within 10 seconds. Treat an unknown code as a failure. | [default to undefined]
**payload** | **string** | The exact signed request body, as a JSON string. Not stored. | [default to undefined]

## Example

```typescript
import { EcommerceV1WebhookWebhookTestResourceTest } from '@hostinger/sdk';

const instance: EcommerceV1WebhookWebhookTestResourceTest = {
    event_id,
    event_type,
    status_code,
    duration_ms,
    response_body,
    error,
    payload,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
