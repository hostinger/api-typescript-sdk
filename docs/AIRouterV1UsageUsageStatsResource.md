# AIRouterV1UsageUsageStatsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**since** | **string** | Start of the period | [optional] [default to undefined]
**until** | **string** | End of the period, when the stats were generated | [optional] [default to undefined]
**totals** | [**AIRouterV1UsageUsageMetricsResource**](AIRouterV1UsageUsageMetricsResource.md) |  | [optional] [default to undefined]
**stats** | [**Array&lt;AIRouterV1UsageUsageStatsBucketResource&gt;**](AIRouterV1UsageUsageStatsBucketResource.md) | Buckets sized by &#x60;period&#x60;, oldest first. Buckets without traffic are omitted | [optional] [default to undefined]

## Example

```typescript
import { AIRouterV1UsageUsageStatsResource } from '@hostinger/sdk';

const instance: AIRouterV1UsageUsageStatsResource = {
    since,
    until,
    totals,
    stats,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
