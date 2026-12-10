# ManagedAppsV1FirewallFirewallRuleResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | Firewall rule ID | [optional] [default to undefined]
**action** | **string** | Only allow rules exist | [optional] [default to undefined]
**protocol** | **string** | Protocol as sent; SSH, HTTP, HTTPS, MySQL and PostgreSQL come back by name with their port | [optional] [default to undefined]
**port** | **string** | &#x60;any&#x60;, a port or a port range | [optional] [default to undefined]
**source** | **string** |  | [optional] [default to undefined]
**source_detail** | **string** | &#x60;any&#x60;, or the IP address or CIDR | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]
**updated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1FirewallFirewallRuleResource } from '@hostinger/sdk';

const instance: ManagedAppsV1FirewallFirewallRuleResource = {
    id,
    action,
    protocol,
    port,
    source,
    source_detail,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
