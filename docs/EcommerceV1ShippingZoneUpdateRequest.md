# EcommerceV1ShippingZoneUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | New zone name. Omit to keep it. | [optional] [default to undefined]
**countries** | [**Array&lt;EcommerceV1ShippingZoneZoneCountry&gt;**](EcommerceV1ShippingZoneZoneCountry.md) | The zone\&#39;s full country list. It replaces the current one: a country or province left out stops shipping through this zone. Omit to only rename. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ShippingZoneUpdateRequest } from '@hostinger/sdk';

const instance: EcommerceV1ShippingZoneUpdateRequest = {
    name,
    countries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
