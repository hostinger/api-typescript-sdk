# ManagedAppsV1ApplicationLogResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service** | **string** | Container that printed the lines, as Docker Compose names it (service and replica number), or &#x60;[error]&#x60; when the logs could not be read | [optional] [default to undefined]
**entries** | [**Array&lt;ManagedAppsV1ApplicationLogEntryResource&gt;**](ManagedAppsV1ApplicationLogEntryResource.md) | Array of [&#x60;ManagedApps.V1.Application.LogEntryResource&#x60;](#model/managedappsv1applicationlogentryresource) | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1ApplicationLogResource } from '@hostinger/sdk';

const instance: ManagedAppsV1ApplicationLogResource = {
    service,
    entries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
