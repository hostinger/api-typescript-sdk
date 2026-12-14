# BillingV1SubscriptionUpgradeUpgradeEstimateResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **string** | Currency code | [optional] [default to undefined]
**subtotal** | **number** | Price of the target plan (exc. VAT), in cents | [optional] [default to undefined]
**discount** | **number** | Discounts, in cents: the upgrade discount, coupons and, for some plans, the credit for the unused time of the current plan | [optional] [default to undefined]
**tax** | **number** | Tax in cents | [optional] [default to undefined]
**total** | **number** | Amount after all discounts, including tax, before credits, in cents | [optional] [default to undefined]
**credits_applied** | **number** | Credits deducted from &#x60;total&#x60;, in cents: the credit for the unused time of the current plan on most plans, plus any credit balance on the account | [optional] [default to undefined]
**amount_due** | **number** | &#x60;total&#x60; minus &#x60;credits_applied&#x60;: the amount charged to the payment method when the upgrade is ordered, in cents | [optional] [default to undefined]

## Example

```typescript
import { BillingV1SubscriptionUpgradeUpgradeEstimateResource } from '@hostinger/sdk';

const instance: BillingV1SubscriptionUpgradeUpgradeEstimateResource = {
    currency,
    subtotal,
    discount,
    tax,
    total,
    credits_applied,
    amount_due,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
