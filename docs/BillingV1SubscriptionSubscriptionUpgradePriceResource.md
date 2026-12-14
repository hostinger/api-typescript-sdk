# BillingV1SubscriptionSubscriptionUpgradePriceResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_price_id** | **string** | Price item ID of the plan the subscription can be upgraded to | [optional] [default to undefined]
**price** | **number** | Upgrade price in cents, before tax. &#x60;null&#x60; when it is not available; the upgrade estimate endpoint gives the exact amount charged. | [optional] [default to undefined]

## Example

```typescript
import { BillingV1SubscriptionSubscriptionUpgradePriceResource } from '@hostinger/sdk';

const instance: BillingV1SubscriptionSubscriptionUpgradePriceResource = {
    item_price_id,
    price,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
