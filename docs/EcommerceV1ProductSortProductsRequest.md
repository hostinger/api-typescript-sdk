# EcommerceV1ProductSortProductsRequest

Send `sort`, `moves` or both.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sort** | **string** | Sort as &#x60;&lt;field&gt;-&lt;asc|desc&gt;&#x60;; bestsellers counts units sold in the last 90 days. The hand-arranged order is kept, and &#x60;custom&#x60; shows it again. | [optional] [default to undefined]
**moves** | [**Array&lt;EcommerceV1ProductSortProductsRequestMovesInner&gt;**](EcommerceV1ProductSortProductsRequestMovesInner.md) | Up to 1000 moves, applied in request order to the order currently shown. Moves save the result as the hand-arranged order and switch the list to &#x60;custom&#x60;. IDs not in the list are ignored. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ProductSortProductsRequest } from '@hostinger/sdk';

const instance: EcommerceV1ProductSortProductsRequest = {
    sort,
    moves,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
