# ManagedAppsV1VirtualMachineSetupRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data_center_id** | **number** | Data center to create the virtual machine in | [default to undefined]
**catalog_application_id** | **number** | Catalog app to deploy once the virtual machine is running | [default to undefined]
**environment** | **string** | .env of the app, one KEY&#x3D;value per line. A setting the catalog generates, such as an access key or the time zone, gets a value when it is left out; a required setting without a value, or a hidden secret copied from Get application settings, is refused. For n8n, N8N_INSTANCE_OWNER_EMAIL and N8N_INSTANCE_OWNER_PASSWORD create the owner account: the password is stored only as a hash, and both settings are removed once the app runs | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1VirtualMachineSetupRequest } from '@hostinger/sdk';

const instance: ManagedAppsV1VirtualMachineSetupRequest = {
    data_center_id,
    catalog_application_id,
    environment,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
