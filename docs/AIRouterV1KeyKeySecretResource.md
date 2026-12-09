# AIRouterV1KeyKeySecretResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | API key ID | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**budget_daily** | **string** | Daily spend cap in credits (1 credit &#x3D; $0.01), &#x60;null&#x60; when unlimited | [optional] [default to undefined]
**budget_monthly** | **string** | Monthly spend cap in credits (1 credit &#x3D; $0.01), &#x60;null&#x60; when unlimited | [optional] [default to undefined]
**blocked_models** | **Array&lt;string&gt;** | Model codes this key cannot call | [optional] [default to undefined]
**expires_at** | **string** | When the key stops working, &#x60;null&#x60; when it never expires | [optional] [default to undefined]
**is_default** | **boolean** | Whether this is the account\&#39;s default key | [optional] [default to undefined]
**is_strict_parameter_mode** | **boolean** | Whether request parameters the model does not support are stripped before it is called | [optional] [default to undefined]
**masked_api_key** | **string** | Masked key for display, &#x60;null&#x60; when the plaintext key is not stored | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]
**api_key** | **string** | Plaintext API key. Store it securely and pass it as a Bearer token to the AI Router | [optional] [default to undefined]

## Example

```typescript
import { AIRouterV1KeyKeySecretResource } from '@hostinger/sdk';

const instance: AIRouterV1KeyKeySecretResource = {
    id,
    name,
    budget_daily,
    budget_monthly,
    blocked_models,
    expires_at,
    is_default,
    is_strict_parameter_mode,
    masked_api_key,
    created_at,
    api_key,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
