# EcommerceV1ShippingRateRateResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The shipping rate ID. | [optional] [default to undefined]
**name** | **string** | The rate name shoppers see at checkout. | [optional] [default to undefined]
**amount** | **number** | Price in the smallest currency unit. Null when the provider calculates it at checkout. | [optional] [default to undefined]
**min_subtotal** | **number** | The rate is offered from this cart subtotal (inclusive), in the smallest currency unit. | [optional] [default to undefined]
**max_subtotal** | **number** | The rate is offered below this cart subtotal (exclusive), in the smallest currency unit. | [optional] [default to undefined]
**min_weight** | **number** | The rate is offered from this total cart weight in grams (inclusive). | [optional] [default to undefined]
**max_weight** | **number** | The rate is offered below this total cart weight in grams (exclusive). | [optional] [default to undefined]
**preselected** | **boolean** | Whether checkout selects this rate by default. | [optional] [default to undefined]
**managed_by** | **string** | Null for a manual flat rate. Otherwise the provider that delivers the rate, e.g. &#x60;lp-express&#x60;; only providers returned by the shipping providers list can be managed here. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ShippingRateRateResource } from '@hostinger/sdk';

const instance: EcommerceV1ShippingRateRateResource = {
    id,
    name,
    amount,
    min_subtotal,
    max_subtotal,
    min_weight,
    max_weight,
    preselected,
    managed_by,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
