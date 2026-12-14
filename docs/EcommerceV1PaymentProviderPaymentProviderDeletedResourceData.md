# EcommerceV1PaymentProviderPaymentProviderDeletedResourceData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The ID of the removed payment method. | [optional] [default to undefined]
**provider_id** | **string** | The gateway the removed method used. | [optional] [default to undefined]
**title** | **string** | What shoppers saw at checkout for the removed method. | [optional] [default to undefined]
**deleted** | **boolean** | Always true. | [optional] [default to undefined]
**store_can_take_payments** | **boolean** | Whether another real payment method still shows at checkout. False means the store cannot take money. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1PaymentProviderPaymentProviderDeletedResourceData } from '@hostinger/sdk';

const instance: EcommerceV1PaymentProviderPaymentProviderDeletedResourceData = {
    id,
    provider_id,
    title,
    deleted,
    store_can_take_payments,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
