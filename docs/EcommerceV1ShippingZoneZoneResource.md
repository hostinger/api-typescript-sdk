# EcommerceV1ShippingZoneZoneResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The shipping zone ID. | [optional] [default to undefined]
**name** | **string** | The zone name. | [optional] [default to undefined]
**currency_code** | **string** | Currency the zone\&#39;s rates are charged in. | [optional] [default to undefined]
**countries** | [**Array&lt;EcommerceV1ShippingZoneZoneResourceCountriesInner&gt;**](EcommerceV1ShippingZoneZoneResourceCountriesInner.md) | Countries the zone ships to. | [optional] [default to undefined]
**rates** | [**Array&lt;EcommerceV1ShippingRateRateResource&gt;**](EcommerceV1ShippingRateRateResource.md) | The zone\&#39;s shipping rates, oldest first. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ShippingZoneZoneResource } from '@hostinger/sdk';

const instance: EcommerceV1ShippingZoneZoneResource = {
    id,
    name,
    currency_code,
    countries,
    rates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
