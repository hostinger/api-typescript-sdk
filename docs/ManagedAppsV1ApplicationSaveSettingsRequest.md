# ManagedAppsV1ApplicationSaveSettingsRequest

Send `content`, `environment` or both. A field left out keeps the file that is on the virtual machine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **string** | The whole docker-compose.yaml. It must parse as YAML, and the first published port must give its container port as a number (&#x60;\&quot;8080:3000\&quot;&#x60;); that service gets public port 80 | [optional] [default to undefined]
**environment** | **string** | The whole .env, one KEY&#x3D;value per line, written as sent: keys left out are removed. A hidden secret line sent back exactly as Get application settings returned it keeps its current value | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1ApplicationSaveSettingsRequest } from '@hostinger/sdk';

const instance: ManagedAppsV1ApplicationSaveSettingsRequest = {
    content,
    environment,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
