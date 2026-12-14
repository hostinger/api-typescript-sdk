# EcommerceV1ProductProductTypeChangePreviewResourceProductsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The product ID. | [optional] [default to undefined]
**title** | **string** | The product name. | [optional] [default to undefined]
**current_type** | **string** | The type now. | [optional] [default to undefined]
**outcome** | **string** | &#x60;convert&#x60; changes it, &#x60;unchanged&#x60; already has the type, &#x60;blocked&#x60; stops the whole change. | [optional] [default to undefined]
**blocked_reasons** | **Array&lt;string&gt;** | &#x60;multiple_variants&#x60;: reduce it to one variant before it can be digital. &#x60;free_price&#x60;: give it a price before it can be physical or service. &#x60;unsupported_current_type&#x60;: its type cannot be changed. | [optional] [default to undefined]
**becomes_draft** | **boolean** | It becomes Inactive because it turns digital without a file. | [optional] [default to undefined]
**removed_sales_channels** | [**Array&lt;EcommerceV1ProductProductTypeChangePreviewResourceProductsInnerRemovedSalesChannelsInner&gt;**](EcommerceV1ProductProductTypeChangePreviewResourceProductsInnerRemovedSalesChannelsInner.md) | Sales channels it leaves because they do not sell the new type. | [optional] [default to undefined]
**retained_unused_data** | **Array&lt;string&gt;** | Data kept but no longer used: &#x60;shipping_details&#x60; (stock, weight, SKU) or &#x60;digital_files&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ProductProductTypeChangePreviewResourceProductsInner } from '@hostinger/sdk';

const instance: EcommerceV1ProductProductTypeChangePreviewResourceProductsInner = {
    id,
    title,
    current_type,
    outcome,
    blocked_reasons,
    becomes_draft,
    removed_sales_channels,
    retained_unused_data,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
