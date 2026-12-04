# VPSV2MetricsUsageMetricsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | **string** | Trailing time range | [optional] [default to undefined]
**resolution** | **string** | Time between data points | [optional] [default to undefined]
**points** | [**Array&lt;VPSV2MetricsUsageMetricsResourcePointsInner&gt;**](VPSV2MetricsUsageMetricsResourcePointsInner.md) | Time-series data points | [optional] [default to undefined]

## Example

```typescript
import { VPSV2MetricsUsageMetricsResource } from '@hostinger/sdk';

const instance: VPSV2MetricsUsageMetricsResource = {
    period,
    resolution,
    points,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
