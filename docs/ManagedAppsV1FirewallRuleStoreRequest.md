# ManagedAppsV1FirewallRuleStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**protocol** | **string** | SSH, HTTP, HTTPS, MySQL and PostgreSQL are stored by name with their port and applied as TCP | [default to undefined]
**port** | **string** | &#x60;any&#x60;, a port (&#x60;22&#x60;) or a range (&#x60;1000:2000&#x60;). Required for TCP and UDP; for SSH, HTTP, HTTPS, MySQL and PostgreSQL leave it out or send their port; for other protocols leave it out or send &#x60;any&#x60; | [optional] [default to undefined]
**source** | **string** |  | [default to undefined]
**source_detail** | **string** | IPv4 or IPv6 address or CIDR, required when &#x60;source&#x60; is &#x60;custom&#x60;; ICMP takes IPv4 only, ICMPv6 IPv6 only | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1FirewallRuleStoreRequest } from '@hostinger/sdk';

const instance: ManagedAppsV1FirewallRuleStoreRequest = {
    protocol,
    port,
    source,
    source_detail,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
