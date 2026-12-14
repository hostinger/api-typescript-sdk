# EcommerceV1OrderUpdateTrackingRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tracking** | [**Array&lt;EcommerceV1OrderUpdateTrackingRequestTrackingInner&gt;**](EcommerceV1OrderUpdateTrackingRequestTrackingInner.md) | The fulfilment\&#39;s complete tracking list. It replaces the current one. | [default to undefined]
**fulfillment_id** | **string** | The fulfilment to update, from the order detail &#x60;fulfillments[].id&#x60;. Omit when the order has exactly one fulfilment that is not canceled. | [optional] [default to undefined]
**notify_customer** | **boolean** | Whether to email the customer about the tracking change. Defaults to true. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1OrderUpdateTrackingRequest } from '@hostinger/sdk';

const instance: EcommerceV1OrderUpdateTrackingRequest = {
    tracking,
    fulfillment_id,
    notify_customer,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
