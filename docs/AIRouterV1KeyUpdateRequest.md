# AIRouterV1KeyUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**budget_daily** | **number** | Daily spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1 | [optional] [default to undefined]
**budget_monthly** | **number** | Monthly spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1. Must not be below &#x60;budget_daily&#x60; | [optional] [default to undefined]
**blocked_models** | **Array&lt;string&gt;** | Model codes this key cannot call, from the AI Router model catalog. Replaces the current list; &#x60;null&#x60; clears it | [optional] [default to undefined]
**expires_at** | **string** | When the key stops working, in the future and no later than 2038-01-19T03:14:07Z. &#x60;null&#x60; means it never expires | [optional] [default to undefined]
**is_default** | **boolean** | &#x60;true&#x60; makes this the account\&#39;s default key and unsets the previous one; &#x60;false&#x60; on the current default key leaves the account without one | [optional] [default to undefined]
**is_strict_parameter_mode** | **boolean** | Strip request parameters the model does not support before it is called | [optional] [default to undefined]

## Example

```typescript
import { AIRouterV1KeyUpdateRequest } from '@hostinger/sdk';

const instance: AIRouterV1KeyUpdateRequest = {
    budget_daily,
    budget_monthly,
    blocked_models,
    expires_at,
    is_default,
    is_strict_parameter_mode,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
