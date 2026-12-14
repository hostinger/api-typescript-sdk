# EcommerceV1ShippingRateUpdateRequest

Omitted fields keep their value. Sending any of min_subtotal, max_subtotal, min_weight or max_weight replaces all of the rate\'s conditions: send every condition the rate should keep.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_id** | **string** | Omit to keep the rate\&#39;s provider. &#x60;manual&#x60; for the store\&#39;s own rate, or a carrier &#x60;id&#x60; from the shipping providers list. | [optional] [default to undefined]
**name** | **string** | Omit to keep the name. Required when moving a carrier rate to &#x60;manual&#x60;. | [optional] [default to undefined]
**amount** | **number** | New price in the smallest unit of the zone currency. 0 is free shipping. | [optional] [default to undefined]
**min_subtotal** | **number** | Offer the rate from this cart subtotal (inclusive), in the smallest currency unit. 0 or null: no minimum. Use subtotal or weight conditions, not both. | [optional] [default to undefined]
**max_subtotal** | **number** | Offer the rate below this cart subtotal (exclusive), in the smallest currency unit. 0 or null: no maximum. | [optional] [default to undefined]
**min_weight** | **number** | Offer the rate from this total cart weight in grams (inclusive). 0 or null: no minimum. | [optional] [default to undefined]
**max_weight** | **number** | Offer the rate below this total cart weight in grams (exclusive). 0 or null: no maximum. | [optional] [default to undefined]
**preselected** | **boolean** | Select this rate by default at checkout. Clears the default from other rates of the zone whose subtotal range overlaps. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ShippingRateUpdateRequest } from '@hostinger/sdk';

const instance: EcommerceV1ShippingRateUpdateRequest = {
    provider_id,
    name,
    amount,
    min_subtotal,
    max_subtotal,
    min_weight,
    max_weight,
    preselected,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
