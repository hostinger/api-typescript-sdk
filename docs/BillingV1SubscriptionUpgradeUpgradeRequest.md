# BillingV1SubscriptionUpgradeUpgradeRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_price_id** | **string** | Price item ID of the target plan, one of the subscription\&#39;s &#x60;upgrade_prices&#x60; | [default to undefined]
**quantity** | **number** | Quantity of the target plan. Defaults to 1; it cannot be lower than the current quantity | [optional] [default to undefined]
**payment_method_id** | **number** | Payment method ID, default will be used if not provided | [optional] [default to undefined]
**coupons** | **Array&lt;any&gt;** | Discount coupon codes. At most one, and it must be valid for upgrades | [optional] [default to undefined]

## Example

```typescript
import { BillingV1SubscriptionUpgradeUpgradeRequest } from '@hostinger/sdk';

const instance: BillingV1SubscriptionUpgradeUpgradeRequest = {
    item_price_id,
    quantity,
    payment_method_id,
    coupons,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
