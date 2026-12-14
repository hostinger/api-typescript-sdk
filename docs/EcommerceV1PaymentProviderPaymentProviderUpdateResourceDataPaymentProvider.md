# EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider

The payment method after the change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The store payment provider row ID. | [optional] [default to undefined]
**provider_id** | **string** | The payment gateway ID, e.g. stripe or manual. | [optional] [default to undefined]
**title** | **string** | What the shopper sees at checkout, or null. | [optional] [default to undefined]
**description** | **string** | A manual method\&#39;s checkout instructions; null for gateways or when unset. | [optional] [default to undefined]
**method_type** | **string** | A manual method\&#39;s kind; null for gateways or when unset. | [optional] [default to undefined]
**is_enabled** | **boolean** | Whether the owner switched this method on. | [optional] [default to undefined]
**status** | **string** | The connection status; null when it could not be checked. | [optional] [default to undefined]
**status_reason** | **string** | Why the gateway restricted the account; null when it is not restricted. | [optional] [default to undefined]
**setup_status** | **string** | Why setup is pending; null when not applicable or unknown. May reflect a previous check when &#x60;status_stale&#x60; is true. | [optional] [default to undefined]
**status_confirmed_at** | **string** | When the gateway last confirmed the account status; null if never. | [optional] [default to undefined]
**status_stale** | **boolean** | Whether the last confirmed status is kept because a refresh failed. | [optional] [default to undefined]
**shows_at_checkout** | **boolean** | Whether the method shows at checkout. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider } from '@hostinger/sdk';

const instance: EcommerceV1PaymentProviderPaymentProviderUpdateResourceDataPaymentProvider = {
    id,
    provider_id,
    title,
    description,
    method_type,
    is_enabled,
    status,
    status_reason,
    setup_status,
    status_confirmed_at,
    status_stale,
    shows_at_checkout,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
