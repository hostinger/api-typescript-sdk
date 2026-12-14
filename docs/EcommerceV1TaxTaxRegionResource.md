# EcommerceV1TaxTaxRegionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The tax region ID. | [optional] [default to undefined]
**name** | **string** | The region name the store owner sees. | [optional] [default to undefined]
**countries** | [**Array&lt;EcommerceV1TaxTaxRegionCountryResource&gt;**](EcommerceV1TaxTaxRegionCountryResource.md) | The countries in the region. | [optional] [default to undefined]
**tax_rates** | [**Array&lt;EcommerceV1TaxTaxRateResource&gt;**](EcommerceV1TaxTaxRateResource.md) | The rate charged in the region. Empty when no rate is set, so its shoppers pay no tax. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1TaxTaxRegionResource } from '@hostinger/sdk';

const instance: EcommerceV1TaxTaxRegionResource = {
    id,
    name,
    countries,
    tax_rates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
