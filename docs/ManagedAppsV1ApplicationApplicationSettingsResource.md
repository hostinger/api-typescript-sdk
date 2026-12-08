# ManagedAppsV1ApplicationApplicationSettingsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_name** | **string** | Docker Compose project name of the installed app | [optional] [default to undefined]
**content** | **string** | docker-compose.yaml of the app | [optional] [default to undefined]
**environment** | **string** | Current .env of the app; secret values come back as &#x60;__REDACTED__&#x60; | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1ApplicationApplicationSettingsResource } from '@hostinger/sdk';

const instance: ManagedAppsV1ApplicationApplicationSettingsResource = {
    project_name,
    content,
    environment,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
