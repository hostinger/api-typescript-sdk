# BillingV1OrderPurchaseRequestItemsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_id** | **string** | Catalog price item ID | [default to undefined]
**quantity** | **number** | Quantity to purchase | [optional] [default to 1]
**metadata** | [**BillingV1OrderPurchaseRequestItemsInnerMetadata**](BillingV1OrderPurchaseRequestItemsInnerMetadata.md) |  | [optional] [default to undefined]

## Example

```typescript
import { BillingV1OrderPurchaseRequestItemsInner } from '@hostinger/sdk';

const instance: BillingV1OrderPurchaseRequestItemsInner = {
    item_id,
    quantity,
    metadata,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
