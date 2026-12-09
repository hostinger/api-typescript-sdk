# AIRouterV1ModelModelPricingResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input_cost_per_token** | **string** | Credits (1 credit &#x3D; $0.01) per input token, 10 decimal places | [optional] [default to undefined]
**output_cost_per_token** | **string** | Credits (1 credit &#x3D; $0.01) per output token, 10 decimal places | [optional] [default to undefined]
**cache_read_cost_per_token** | **string** | Credits (1 credit &#x3D; $0.01) per input token read from the cache, 10 decimal places, &#x60;null&#x60; when not priced | [optional] [default to undefined]
**cache_write_cost_per_token** | **string** | Credits (1 credit &#x3D; $0.01) per input token written to the cache, 10 decimal places, &#x60;null&#x60; when not priced | [optional] [default to undefined]
**cache_write_1h_cost_per_token** | **string** | Credits (1 credit &#x3D; $0.01) per input token written to the one-hour cache, 10 decimal places, &#x60;null&#x60; when not priced | [optional] [default to undefined]

## Example

```typescript
import { AIRouterV1ModelModelPricingResource } from '@hostinger/sdk';

const instance: AIRouterV1ModelModelPricingResource = {
    input_cost_per_token,
    output_cost_per_token,
    cache_read_cost_per_token,
    cache_write_cost_per_token,
    cache_write_1h_cost_per_token,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
