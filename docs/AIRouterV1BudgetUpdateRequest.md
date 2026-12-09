# AIRouterV1BudgetUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**budget_daily** | **number** | Account-wide daily spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1 | [default to undefined]
**budget_monthly** | **number** | Account-wide monthly spend cap in credits (1 credit &#x3D; $0.01), at most 10 decimal places. &#x60;0&#x60; or &#x60;null&#x60; means unlimited, otherwise at least 1. Must not be below &#x60;budget_daily&#x60; | [default to undefined]

## Example

```typescript
import { AIRouterV1BudgetUpdateRequest } from '@hostinger/sdk';

const instance: AIRouterV1BudgetUpdateRequest = {
    budget_daily,
    budget_monthly,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
