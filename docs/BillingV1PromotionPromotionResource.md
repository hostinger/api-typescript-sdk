# BillingV1PromotionPromotionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** | Promotion code to pass to the claim endpoint | [optional] [default to undefined]
**name** | **string** | Promotion name | [optional] [default to undefined]
**type** | **string** |  | [optional] [default to undefined]
**item** | [**BillingV1PromotionPromotionItemResource**](BillingV1PromotionPromotionItemResource.md) |  | [optional] [default to undefined]
**trial_type** | **string** | Kind of trial, set only for &#x60;typed_trial&#x60; promotions; &#x60;null&#x60; otherwise | [optional] [default to undefined]
**trial_duration_days** | **number** | How many days the trial lasts once claimed | [optional] [default to undefined]
**expires_at** | **string** | When the promotion stops being claimable | [optional] [default to undefined]

## Example

```typescript
import { BillingV1PromotionPromotionResource } from '@hostinger/sdk';

const instance: BillingV1PromotionPromotionResource = {
    code,
    name,
    type,
    item,
    trial_type,
    trial_duration_days,
    expires_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
