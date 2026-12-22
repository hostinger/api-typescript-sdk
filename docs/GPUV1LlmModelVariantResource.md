# GPUV1LlmModelVariantResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | LLM model variant ID | [optional] [default to undefined]
**model_tag** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**parameter_count** | **number** |  | [optional] [default to undefined]
**context_length** | **number** | Context window in tokens | [optional] [default to undefined]
**size** | **number** | Model size in bytes | [optional] [default to undefined]
**pool_groups** | [**Array&lt;GPUV1LlmModelVariantPoolGroupResource&gt;**](GPUV1LlmModelVariantPoolGroupResource.md) | Array of [&#x60;GPU.V1.LlmModel.VariantPoolGroupResource&#x60;](#model/gpuv1llmmodelvariantpoolgroupresource) | [optional] [default to undefined]

## Example

```typescript
import { GPUV1LlmModelVariantResource } from '@hostinger/sdk';

const instance: GPUV1LlmModelVariantResource = {
    id,
    model_tag,
    description,
    parameter_count,
    context_length,
    size,
    pool_groups,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
