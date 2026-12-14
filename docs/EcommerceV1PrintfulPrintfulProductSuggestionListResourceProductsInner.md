# EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | The Printful catalog product ID. | [optional] [default to undefined]
**title** | **string** | The product title in Printful. | [optional] [default to undefined]
**url** | **string** | Where the owner designs this product in Printful; null when no link is known. | [optional] [default to undefined]
**image** | **string** | The product image URL. | [optional] [default to undefined]
**colors** | [**Array&lt;EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInnerColorsInner&gt;**](EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInnerColorsInner.md) | The colors the product comes in. | [optional] [default to undefined]
**sizes** | **Array&lt;string&gt;** | The sizes the product comes in. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner } from '@hostinger/sdk';

const instance: EcommerceV1PrintfulPrintfulProductSuggestionListResourceProductsInner = {
    id,
    title,
    url,
    image,
    colors,
    sizes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
