# ManagedAppsV1ApplicationDeployRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**environment** | **string** | .env of the app, one KEY&#x3D;value per line. A setting the catalog generates, such as an access key or the time zone, gets a value when it is left out; a required setting without a value is refused. For n8n, N8N_INSTANCE_OWNER_EMAIL and N8N_INSTANCE_OWNER_PASSWORD set the owner account: the password is stored only as a hash, and both settings are removed once the app runs | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1ApplicationDeployRequest } from '@hostinger/sdk';

const instance: ManagedAppsV1ApplicationDeployRequest = {
    environment,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
