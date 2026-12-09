# ManagedAppsV1ApplicationContainerResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **string** | Docker Compose service the container runs | [optional] [default to undefined]
**state** | **string** | Docker container state, such as &#x60;running&#x60;, &#x60;restarting&#x60;, &#x60;exited&#x60; or &#x60;created&#x60; | [optional] [default to undefined]
**health** | **string** | Docker health check result, such as &#x60;starting&#x60;, &#x60;healthy&#x60; or &#x60;unhealthy&#x60;; null when the service has no health check | [optional] [default to undefined]
**is_main** | **boolean** | Whether this is the app\&#39;s main service, the one that decides whether the app is ready | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1ApplicationContainerResource } from '@hostinger/sdk';

const instance: ManagedAppsV1ApplicationContainerResource = {
    service,
    state,
    health,
    is_main,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
