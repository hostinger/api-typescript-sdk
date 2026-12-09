# AIRouterV1ModelModelResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | Model ID | [optional] [default to undefined]
**code** | **string** | Model code to pass as &#x60;model&#x60; in AI Router requests and in a key\&#39;s &#x60;blocked_models&#x60; | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**owned_by** | **string** | Model provider | [optional] [default to undefined]
**is_featured** | **boolean** | Whether the model is highlighted in the catalog | [optional] [default to undefined]
**labels** | **Array&lt;string&gt;** | Display labels, in catalog order | [optional] [default to undefined]
**pricing** | [**AIRouterV1ModelModelPricingResource**](AIRouterV1ModelModelPricingResource.md) |  | [optional] [default to undefined]
**max_input_tokens** | **number** | Most input tokens a request can send | [optional] [default to undefined]
**max_output_tokens** | **number** | Most tokens a response can contain | [optional] [default to undefined]
**context_size** | **number** | Context window in tokens | [optional] [default to undefined]
**expiration_date** | **string** | When the model stops being available, &#x60;null&#x60; when no date is set | [optional] [default to undefined]
**supported_parameters** | **Array&lt;string&gt;** | Request parameters the model accepts, &#x60;null&#x60; when not declared | [optional] [default to undefined]
**supported_endpoints** | **Array&lt;string&gt;** | AI Router endpoints the model can be called through | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AIRouterV1ModelModelResource } from '@hostinger/sdk';

const instance: AIRouterV1ModelModelResource = {
    id,
    code,
    name,
    owned_by,
    is_featured,
    labels,
    pricing,
    max_input_tokens,
    max_output_tokens,
    context_size,
    expiration_date,
    supported_parameters,
    supported_endpoints,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
