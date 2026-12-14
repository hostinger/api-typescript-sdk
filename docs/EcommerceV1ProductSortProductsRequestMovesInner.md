# EcommerceV1ProductSortProductsRequestMovesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Product to move. | [default to undefined]
**after_id** | **string** | Product to place it right after; null moves it to the start, an ID not in the list to the end. | [default to undefined]

## Example

```typescript
import { EcommerceV1ProductSortProductsRequestMovesInner } from '@hostinger/sdk';

const instance: EcommerceV1ProductSortProductsRequestMovesInner = {
    id,
    after_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
