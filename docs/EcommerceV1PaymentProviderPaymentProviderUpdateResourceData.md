# EcommerceV1PaymentProviderPaymentProviderUpdateResourceData


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**payment_provider** | [**EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider**](EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider.md) |  | [optional] [default to undefined]
**express_checkout_enabled** | **boolean** | Whether Stripe express checkout is on. Null for every other gateway. | [optional] [default to undefined]
**apple_pay** | [**EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay**](EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay.md) |  | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1PaymentProviderPaymentProviderUpdateResourceData } from '@hostinger/sdk';

const instance: EcommerceV1PaymentProviderPaymentProviderUpdateResourceData = {
    payment_provider,
    express_checkout_enabled,
    apple_pay,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
