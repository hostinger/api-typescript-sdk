# EcommerceV1TaxTaxRegionCountry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_code** | **string** | Lowercase ISO 3166-1 alpha-2 code from the tax region countries list. | [default to undefined]
**provinces** | **Array&lt;string&gt;** | Province codes the region covers, from the tax region countries list. Send [] when the country has none. | [default to undefined]

## Example

```typescript
import { EcommerceV1TaxTaxRegionCountry } from '@hostinger/sdk';

const instance: EcommerceV1TaxTaxRegionCountry = {
    country_code,
    provinces,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
