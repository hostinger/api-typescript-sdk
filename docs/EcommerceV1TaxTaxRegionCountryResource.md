# EcommerceV1TaxTaxRegionCountryResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **string** | Lowercase ISO 3166-1 alpha-2 country code. | [optional] [default to undefined]
**provinces** | **Array&lt;string&gt;** | Province codes prefixed with the country code, e.g. &#x60;us-ca&#x60;; empty when the country is taxed as one unit. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1TaxTaxRegionCountryResource } from '@hostinger/sdk';

const instance: EcommerceV1TaxTaxRegionCountryResource = {
    country_code,
    provinces,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
