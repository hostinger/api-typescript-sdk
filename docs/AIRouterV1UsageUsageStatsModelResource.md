# AIRouterV1UsageUsageStatsModelResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **string** | Model code | [optional] [default to undefined]
**name** | **string** | Model name from the catalog, &#x60;null&#x60; when the model is no longer in it | [optional] [default to undefined]
**requests** | **number** |  | [optional] [default to undefined]
**errors** | **number** |  | [optional] [default to undefined]
**input_tokens** | **number** |  | [optional] [default to undefined]
**output_tokens** | **number** |  | [optional] [default to undefined]
**cache_read_tokens** | **number** |  | [optional] [default to undefined]
**cache_write_tokens** | **number** |  | [optional] [default to undefined]
**charged_cost** | **string** | Credits charged (1 credit &#x3D; $0.01), 8 decimal places | [optional] [default to undefined]
**cache_optimization** | **string** | Credits saved by prompt caching (1 credit &#x3D; $0.01), 8 decimal places, informational only | [optional] [default to undefined]
**avg_latency_ms** | **number** | Mean request latency in milliseconds, &#x60;0&#x60; when there were no requests | [optional] [default to undefined]

## Example

```typescript
import { AIRouterV1UsageUsageStatsModelResource } from '@hostinger/sdk';

const instance: AIRouterV1UsageUsageStatsModelResource = {
    model,
    name,
    requests,
    errors,
    input_tokens,
    output_tokens,
    cache_read_tokens,
    cache_write_tokens,
    charged_cost,
    cache_optimization,
    avg_latency_ms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
