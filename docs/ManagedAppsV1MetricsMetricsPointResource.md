# ManagedAppsV1MetricsMetricsPointResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **number** | Start of the interval, Unix timestamp | [optional] [default to undefined]
**cpu_usage_avg** | **number** | Average CPU usage over the interval, in percent | [optional] [default to undefined]
**cpu_usage_max** | **number** | Peak CPU usage over the interval, in percent | [optional] [default to undefined]
**memory_used_avg** | **number** | Average used memory over the interval, in bytes | [optional] [default to undefined]
**memory_used_max** | **number** | Peak used memory over the interval, in bytes | [optional] [default to undefined]
**memory_total** | **number** | Total memory of the virtual machine, in bytes | [optional] [default to undefined]
**disk_used_avg** | **number** | Average used disk space over the interval, in bytes | [optional] [default to undefined]
**disk_used_max** | **number** | Peak used disk space over the interval, in bytes | [optional] [default to undefined]
**bandwidth_in** | **number** | Bytes received over the interval | [optional] [default to undefined]
**bandwidth_out** | **number** | Bytes sent over the interval | [optional] [default to undefined]
**bandwidth_month_total** | **number** | Bytes received and sent since the first of the month (UTC) up to this point | [optional] [default to undefined]
**cpu_limit** | **number** | CPU limit in percent, &#x60;null&#x60; without a limit | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1MetricsMetricsPointResource } from '@hostinger/sdk';

const instance: ManagedAppsV1MetricsMetricsPointResource = {
    timestamp,
    cpu_usage_avg,
    cpu_usage_max,
    memory_used_avg,
    memory_used_max,
    memory_total,
    disk_used_avg,
    disk_used_max,
    bandwidth_in,
    bandwidth_out,
    bandwidth_month_total,
    cpu_limit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
