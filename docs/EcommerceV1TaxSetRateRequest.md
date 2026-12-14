# EcommerceV1TaxSetRateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** | The tax name shown to shoppers, such as VAT or GST. | [default to undefined]
**rate** | **number** | The rate as a percentage with at most 3 decimal places; 21 means 21%. | [default to undefined]
**is_applied_to_shipping** | **boolean** | Whether the rate is also charged on shipping. Omit to keep the current value (false for a new rate). | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1TaxSetRateRequest } from '@hostinger/sdk';

const instance: EcommerceV1TaxSetRateRequest = {
    code,
    rate,
    is_applied_to_shipping,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
