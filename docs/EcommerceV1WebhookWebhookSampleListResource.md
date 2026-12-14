# EcommerceV1WebhookWebhookSampleListResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**samples** | [**Array&lt;EcommerceV1WebhookWebhookEnvelopeResource&gt;**](EcommerceV1WebhookWebhookEnvelopeResource.md) | Unsigned event envelopes shaped like real deliveries, newest first, always with full &#x60;data&#x60;, returned byte for byte as medusa built them. Sample IDs have the &#x60;msg_sample_&#x60; prefix and are not stored. | [default to undefined]

## Example

```typescript
import { EcommerceV1WebhookWebhookSampleListResource } from '@hostinger/sdk';

const instance: EcommerceV1WebhookWebhookSampleListResource = {
    samples,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
