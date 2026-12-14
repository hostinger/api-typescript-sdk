# EcommerceV1ShippingZoneStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Zone name the store owner sees in the admin. | [default to undefined]
**countries** | [**Array&lt;EcommerceV1ShippingZoneZoneCountry&gt;**](EcommerceV1ShippingZoneZoneCountry.md) | Countries the zone ships to. A country or province can belong to only one zone of the store. | [default to undefined]
**price** | **number** | Price of the zone\&#39;s first flat rate in the smallest currency unit (e.g. cents). 0 is free shipping. | [default to undefined]

## Example

```typescript
import { EcommerceV1ShippingZoneStoreRequest } from '@hostinger/sdk';

const instance: EcommerceV1ShippingZoneStoreRequest = {
    name,
    countries,
    price,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
