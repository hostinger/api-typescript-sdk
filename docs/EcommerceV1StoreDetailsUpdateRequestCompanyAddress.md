# EcommerceV1StoreDetailsUpdateRequestCompanyAddress

Business address fields to change; omitted fields keep their values, null clears one. The country cannot be changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address_1** | **string** |  | [optional] [default to undefined]
**city** | **string** |  | [optional] [default to undefined]
**province_code** | **string** |  | [optional] [default to undefined]
**postal_code** | **string** |  | [optional] [default to undefined]
**phone** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1StoreDetailsUpdateRequestCompanyAddress } from '@hostinger/sdk';

const instance: EcommerceV1StoreDetailsUpdateRequestCompanyAddress = {
    address_1,
    city,
    province_code,
    postal_code,
    phone,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
