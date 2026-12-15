# ReachV1ProfilesDomainsSpfTreeNodeResource

An SPF record with every `include` and `redirect` expanded.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | [optional] [default to undefined]
**record** | **string** | SPF record found on the domain, &#x60;null&#x60; when there is none. | [optional] [default to undefined]
**mechanisms** | [**Array&lt;ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner&gt;**](ReachV1ProfilesDomainsSpfTreeNodeResourceMechanismsInner.md) |  | [optional] [default to undefined]
**children** | [**Array&lt;ReachV1ProfilesDomainsSpfTreeNodeResource&gt;**](ReachV1ProfilesDomainsSpfTreeNodeResource.md) | Expanded records of the includes and the redirect. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1ProfilesDomainsSpfTreeNodeResource } from '@hostinger/sdk';

const instance: ReachV1ProfilesDomainsSpfTreeNodeResource = {
    domain,
    record,
    mechanisms,
    children,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
