# EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery

The delivery with every attempt in order, first attempt first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**endpoint_id** | **string** |  | [default to undefined]
**event_id** | **string** | Event ID; equal to the &#x60;webhook-id&#x60; header and the envelope &#x60;id&#x60;. | [default to undefined]
**event_type** | **string** |  | [default to undefined]
**event_occurred_at** | **string** |  | [default to undefined]
**truncated** | **boolean** | True when the delivered body was a pointer to the frozen payload; read the full payload with the event payload operation. | [default to undefined]
**payload_expires_at** | **string** | After this time the payload and response snippets are cleared; audit metadata remains. | [default to undefined]
**status** | **string** |  | [default to undefined]
**attempt_count** | **number** |  | [default to undefined]
**next_attempt_at** | **string** | When the next attempt is due; null unless pending or retrying. | [default to undefined]
**last_error** | **string** | Latest attempt failure code, or &#x60;retry_window_exhausted&#x60;; null before any failure and after success. &#x60;receiver_http_&lt;status&gt;&#x60;: the receiver answered with that non-2xx status. | [default to undefined]
**cancellation_reason** | **string** | Why the delivery stopped without being sent; a local decision, not a receiver failure. | [default to undefined]
**cancelled_at** | **string** |  | [default to undefined]
**completed_at** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**attempts** | [**Array&lt;EcommerceV1WebhookWebhookDeliveryAttemptResource&gt;**](EcommerceV1WebhookWebhookDeliveryAttemptResource.md) |  | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery } from '@hostinger/sdk';

const instance: EcommerceV1WebhookWebhookDeliveryDetailResourceDelivery = {
    id,
    endpoint_id,
    event_id,
    event_type,
    event_occurred_at,
    truncated,
    payload_expires_at,
    status,
    attempt_count,
    next_attempt_at,
    last_error,
    cancellation_reason,
    cancelled_at,
    completed_at,
    created_at,
    updated_at,
    attempts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
