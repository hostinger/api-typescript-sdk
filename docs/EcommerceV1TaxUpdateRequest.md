# EcommerceV1TaxUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | The region name the store owner sees. Omit to keep it. | [optional] [default to undefined]
**countries** | [**Array&lt;EcommerceV1TaxTaxRegionCountry&gt;**](EcommerceV1TaxTaxRegionCountry.md) | The full country list for the region. It replaces the saved list, so include every country to keep. | [default to undefined]

## Example

```typescript
import { EcommerceV1TaxUpdateRequest } from '@hostinger/sdk';

const instance: EcommerceV1TaxUpdateRequest = {
    name,
    countries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
