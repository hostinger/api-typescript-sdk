# VPSV1CpuUsageProcessCpuUsageProcessResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**command** | **string** | Process command line, truncated when long | [optional] [default to undefined]
**percentage** | **number** | CPU usage of the process in percent when the snapshot was recorded | [optional] [default to undefined]
**created_at** | **string** | When the snapshot was recorded (minute precision). Processes sharing this value belong to the same snapshot. | [optional] [default to undefined]

## Example

```typescript
import { VPSV1CpuUsageProcessCpuUsageProcessResource } from '@hostinger/sdk';

const instance: VPSV1CpuUsageProcessCpuUsageProcessResource = {
    command,
    percentage,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
