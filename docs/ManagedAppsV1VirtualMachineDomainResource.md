# ManagedAppsV1VirtualMachineDomainResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fqdn** | **string** | Host name without scheme | [optional] [default to undefined]
**is_primary** | **boolean** | Whether the app opens on this domain | [optional] [default to undefined]
**state** | **string** | &#x60;pending&#x60; until the domain answers, &#x60;deleted&#x60; once the virtual machine is destroyed | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1VirtualMachineDomainResource } from '@hostinger/sdk';

const instance: ManagedAppsV1VirtualMachineDomainResource = {
    fqdn,
    is_primary,
    state,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
