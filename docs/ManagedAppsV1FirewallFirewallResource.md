# ManagedAppsV1FirewallFirewallResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | Firewall ID | [optional] [default to undefined]
**name** | **string** | Firewall name | [optional] [default to undefined]
**is_enabled** | **boolean** | While any firewall of the virtual machine is enabled, inbound traffic its rules do not allow is dropped | [optional] [default to undefined]
**is_synced** | **boolean** | &#x60;false&#x60; while rule changes of an enabled firewall are not applied yet; sync the firewalls to apply them | [optional] [default to undefined]
**rules_count** | **number** |  | [optional] [default to undefined]
**rules** | [**Array&lt;ManagedAppsV1FirewallFirewallRuleResource&gt;**](ManagedAppsV1FirewallFirewallRuleResource.md) | Array of [&#x60;ManagedApps.V1.Firewall.FirewallRuleResource&#x60;](#model/managedappsv1firewallfirewallruleresource) | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]
**updated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1FirewallFirewallResource } from '@hostinger/sdk';

const instance: ManagedAppsV1FirewallFirewallResource = {
    id,
    name,
    is_enabled,
    is_synced,
    rules_count,
    rules,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
