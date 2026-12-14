# EcommerceV1TaxStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | The region name the store owner sees. | [default to undefined]
**countries** | [**Array&lt;EcommerceV1TaxTaxRegionCountry&gt;**](EcommerceV1TaxTaxRegionCountry.md) | The countries in the region, each once. A country or province can be in only one region of the store. | [default to undefined]

## Example

```typescript
import { EcommerceV1TaxStoreRequest } from '@hostinger/sdk';

const instance: EcommerceV1TaxStoreRequest = {
    name,
    countries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
