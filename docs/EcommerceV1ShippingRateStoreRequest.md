# EcommerceV1ShippingRateStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider_id** | **string** | Who delivers: &#x60;manual&#x60; (default) for the store\&#39;s own rate, or a carrier &#x60;id&#x60; from the shipping providers list. | [optional] [default to undefined]
**name** | **string** | Name shoppers see at checkout. Required for a &#x60;manual&#x60; rate; a carrier rate takes the carrier\&#39;s name. | [optional] [default to undefined]
**amount** | **number** | Price in the smallest unit of the zone currency (e.g. cents). 0 is free shipping. | [default to undefined]
**min_subtotal** | **number** | Offer the rate from this cart subtotal (inclusive), in the smallest currency unit. 0 or null: no minimum. Use subtotal or weight conditions, not both. | [optional] [default to undefined]
**max_subtotal** | **number** | Offer the rate below this cart subtotal (exclusive), in the smallest currency unit. 0 or null: no maximum. | [optional] [default to undefined]
**min_weight** | **number** | Offer the rate from this total cart weight in grams (inclusive). 0 or null: no minimum. | [optional] [default to undefined]
**max_weight** | **number** | Offer the rate below this total cart weight in grams (exclusive). 0 or null: no maximum. | [optional] [default to undefined]
**preselected** | **boolean** | Select this rate by default at checkout. Clears the default from other rates of the zone whose subtotal range overlaps. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ShippingRateStoreRequest } from '@hostinger/sdk';

const instance: EcommerceV1ShippingRateStoreRequest = {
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
