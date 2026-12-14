# EcommerceV1TaxTaxRateResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The tax rate ID. | [optional] [default to undefined]
**code** | **string** | The tax name shown to shoppers. | [optional] [default to undefined]
**rate** | **number** | The rate as a percentage; 21 means 21%. | [optional] [default to undefined]
**is_applied_to_shipping** | **boolean** | Whether the rate is also charged on shipping. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1TaxTaxRateResource } from '@hostinger/sdk';

const instance: EcommerceV1TaxTaxRateResource = {
    id,
    code,
    rate,
    is_applied_to_shipping,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
