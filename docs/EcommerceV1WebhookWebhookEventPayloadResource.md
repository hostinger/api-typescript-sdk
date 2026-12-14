# EcommerceV1WebhookWebhookEventPayloadResource

The full event envelope captured when the event happened, returned byte for byte as medusa stored it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Event ID; equal to the &#x60;webhook-id&#x60; header. Samples use the &#x60;msg_sample_&#x60; prefix. | [default to undefined]
**type** | **string** |  | [default to undefined]
**schema_version** | **string** |  | [default to undefined]
**occurred_at** | **string** |  | [default to undefined]
**store_id** | **string** |  | [default to undefined]
**sales_channel_id** | **string** | Order and fulfillment events: the order\&#39;s sales channel, or null. | [optional] [default to undefined]
**sales_channel_ids** | **Array&lt;string&gt;** | Product events: channels the product is visible on. | [optional] [default to undefined]
**ordering_key** | **string** |  | [default to undefined]
**version** | **string** |  | [default to undefined]
**data** | **{ [key: string]: any; }** | The event object: &#x60;order&#x60;, &#x60;fulfillment&#x60; or &#x60;product&#x60;, keyed by its kind. | [default to undefined]

## Example

```typescript
import { EcommerceV1WebhookWebhookEventPayloadResource } from '@hostinger/sdk';

const instance: EcommerceV1WebhookWebhookEventPayloadResource = {
    id,
    type,
    schema_version,
    occurred_at,
    store_id,
    sales_channel_id,
    sales_channel_ids,
    ordering_key,
    version,
    data,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
