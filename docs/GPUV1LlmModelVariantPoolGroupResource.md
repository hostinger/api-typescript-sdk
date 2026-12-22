# GPUV1LlmModelVariantPoolGroupResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | GPU pool group ID, used as &#x60;pool_group_id&#x60; when creating an LLM instance | [optional] [default to undefined]
**name** | **string** | GPU model | [optional] [default to undefined]
**is_available** | **boolean** | Whether the variant can be booked on this GPU group right now | [optional] [default to undefined]
**min_price_per_hour** | **number** | Lowest hourly price on this GPU group, in credit cents (100 &#x3D; 1 credit) | [optional] [default to undefined]

## Example

```typescript
import { GPUV1LlmModelVariantPoolGroupResource } from '@hostinger/sdk';

const instance: GPUV1LlmModelVariantPoolGroupResource = {
    id,
    name,
    is_available,
    min_price_per_hour,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
