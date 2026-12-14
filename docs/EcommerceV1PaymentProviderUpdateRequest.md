# EcommerceV1PaymentProviderUpdateRequest

`title`, `description` and `method_type` apply to manual methods only; `express_checkout_enabled` and `apple_pay_enabled` apply to Stripe only. Send at least one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** | The name shoppers see at checkout, such as \&quot;Cash on delivery\&quot;. | [optional] [default to undefined]
**description** | **string** | Instructions shown to shoppers who pick this method, such as bank details. Plain text or simple HTML. | [optional] [default to undefined]
**method_type** | **string** | What kind of offline payment this is. | [optional] [default to undefined]
**express_checkout_enabled** | **boolean** | Stripe only. True shows wallet buttons such as Apple Pay and Google Pay at checkout. | [optional] [default to undefined]
**apple_pay_enabled** | **boolean** | Stripe only. Offers Apple Pay among the express checkout wallets; needs express checkout on. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1PaymentProviderUpdateRequest } from '@hostinger/sdk';

const instance: EcommerceV1PaymentProviderUpdateRequest = {
    title,
    description,
    method_type,
    express_checkout_enabled,
    apple_pay_enabled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
