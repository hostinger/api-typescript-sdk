# ManagedAppsV1VirtualMachineVirtualMachineResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Virtual machine ID | [optional] [default to undefined]
**hostname** | **string** |  | [optional] [default to undefined]
**data_center** | [**ManagedAppsV1DataCenterDataCenterResource**](ManagedAppsV1DataCenterDataCenterResource.md) |  | [optional] [default to undefined]
**state** | **string** | &#x60;initial&#x60; until the virtual machine is set up | [optional] [default to undefined]
**action_lock** | **string** | Whether an action is in progress on the virtual machine | [optional] [default to undefined]
**domains** | [**Array&lt;ManagedAppsV1VirtualMachineDomainResource&gt;**](ManagedAppsV1VirtualMachineDomainResource.md) | Array of [&#x60;ManagedApps.V1.VirtualMachine.DomainResource&#x60;](#model/managedappsv1virtualmachinedomainresource) | [optional] [default to undefined]
**ip_addresses** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**cpu_count** | **number** |  | [optional] [default to undefined]
**memory_bytes** | **number** |  | [optional] [default to undefined]
**disk_bytes** | **number** |  | [optional] [default to undefined]
**bandwidth_bytes** | **number** | Monthly bandwidth quota, &#x60;null&#x60; until one is assigned | [optional] [default to undefined]
**applications** | [**Array&lt;ManagedAppsV1ApplicationApplicationResource&gt;**](ManagedAppsV1ApplicationApplicationResource.md) | Array of [&#x60;ManagedApps.V1.Application.ApplicationResource&#x60;](#model/managedappsv1applicationapplicationresource) | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1VirtualMachineVirtualMachineResource } from '@hostinger/sdk';

const instance: ManagedAppsV1VirtualMachineVirtualMachineResource = {
    id,
    hostname,
    data_center,
    state,
    action_lock,
    domains,
    ip_addresses,
    cpu_count,
    memory_bytes,
    disk_bytes,
    bandwidth_bytes,
    applications,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
