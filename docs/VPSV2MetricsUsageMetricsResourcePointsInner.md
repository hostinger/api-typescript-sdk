# VPSV2MetricsUsageMetricsResourcePointsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **number** |  | [optional] [default to undefined]
**cpu_usage** | [**VPSV2MetricsUsageMetricsResourcePointsInnerCpuUsage**](VPSV2MetricsUsageMetricsResourcePointsInnerCpuUsage.md) |  | [optional] [default to undefined]
**cpu_usage_throttled** | [**VPSV2MetricsUsageMetricsResourcePointsInnerCpuUsageThrottled**](VPSV2MetricsUsageMetricsResourcePointsInnerCpuUsageThrottled.md) |  | [optional] [default to undefined]
**memory** | [**VPSV2MetricsUsageMetricsResourcePointsInnerMemory**](VPSV2MetricsUsageMetricsResourcePointsInnerMemory.md) |  | [optional] [default to undefined]
**disk** | [**VPSV2MetricsUsageMetricsResourcePointsInnerDisk**](VPSV2MetricsUsageMetricsResourcePointsInnerDisk.md) |  | [optional] [default to undefined]
**bandwidth** | [**VPSV2MetricsUsageMetricsResourcePointsInnerBandwidth**](VPSV2MetricsUsageMetricsResourcePointsInnerBandwidth.md) |  | [optional] [default to undefined]
**uptime** | **number** | Uptime in seconds | [optional] [default to undefined]
**cpu_limit** | **number** | CPU limit in percentage, 0 - 100% | [optional] [default to undefined]

## Example

```typescript
import { VPSV2MetricsUsageMetricsResourcePointsInner } from '@hostinger/sdk';

const instance: VPSV2MetricsUsageMetricsResourcePointsInner = {
    timestamp,
    cpu_usage,
    cpu_usage_throttled,
    memory,
    disk,
    bandwidth,
    uptime,
    cpu_limit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
