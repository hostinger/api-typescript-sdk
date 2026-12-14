# EcommerceV1ShippingZoneZoneCountry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **string** | ISO 3166-1 alpha-2 country code. | [default to undefined]
**provinces** | **Array&lt;string&gt;** | ISO 3166-2 province codes, e.g. &#x60;ca-bc&#x60;. Only US, CA, AU, BR and IN take provinces; omit or send [] to cover the whole country. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ShippingZoneZoneCountry } from '@hostinger/sdk';

const instance: EcommerceV1ShippingZoneZoneCountry = {
    country_code,
    provinces,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
