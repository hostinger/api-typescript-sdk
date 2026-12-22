# GPUV1LlmInstanceStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**llm_model_variant_id** | **number** | LLM model variant ID from the LLM model variant list | [default to undefined]
**pool_group_id** | **number** | GPU pool group ID from the &#x60;pool_groups&#x60; of the selected variant | [default to undefined]
**name** | **string** | Instance name, unique among your instances. Letters, numbers, dashes and underscores only | [default to undefined]
**public_keys** | **Array&lt;string&gt;** | SSH public keys to add to the instance | [optional] [default to undefined]

## Example

```typescript
import { GPUV1LlmInstanceStoreRequest } from '@hostinger/sdk';

const instance: GPUV1LlmInstanceStoreRequest = {
    llm_model_variant_id,
    pool_group_id,
    name,
    public_keys,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
