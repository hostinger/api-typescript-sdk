# EcommerceV1OrderOrderShippingMethodResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The shipping method ID. | [optional] [default to undefined]
**shipping_option_id** | **string** | The ID of the shipping option the method was created from. | [optional] [default to undefined]
**name** | **string** | The shipping option name as the customer selected it, such as &#x60;DPD Home&#x60;. It stays the same when the option is later renamed or deleted. Null for orders whose method was created before the name was recorded; the current option name is not substituted. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1OrderOrderShippingMethodResource } from '@hostinger/sdk';

const instance: EcommerceV1OrderOrderShippingMethodResource = {
    id,
    shipping_option_id,
    name,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
