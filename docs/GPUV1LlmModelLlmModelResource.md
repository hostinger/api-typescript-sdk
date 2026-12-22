# GPUV1LlmModelLlmModelResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | LLM model ID | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**provider** | **string** |  | [optional] [default to undefined]
**capabilities** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**is_popular** | **boolean** |  | [optional] [default to undefined]
**min_price_per_hour** | **number** | Lowest hourly price among the model variants, in credit cents (100 &#x3D; 1 credit) | [optional] [default to undefined]
**dark_image_id** | **string** | Dark theme icon image ID | [optional] [default to undefined]
**light_image_id** | **string** | Light theme icon image ID | [optional] [default to undefined]

## Example

```typescript
import { GPUV1LlmModelLlmModelResource } from '@hostinger/sdk';

const instance: GPUV1LlmModelLlmModelResource = {
    id,
    name,
    provider,
    capabilities,
    description,
    is_popular,
    min_price_per_hour,
    dark_image_id,
    light_image_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
