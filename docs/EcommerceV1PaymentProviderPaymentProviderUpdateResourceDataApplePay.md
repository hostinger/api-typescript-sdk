# EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay

The Apple Pay result when this call changed it; null otherwise.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** | The Apple Pay preference Stripe now holds; &#x60;unknown&#x60; when Stripe could not confirm it. | [optional] [default to undefined]
**inactive_domains** | **Array&lt;string&gt;** | Store domains where Apple Pay does not show yet. Empty when it shows everywhere. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay } from '@hostinger/sdk';

const instance: EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataApplePay = {
    status,
    inactive_domains,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
