# ReachV1ProfilesDomainsSpfStatusResource

SPF record of the connected sending domain and what is wrong with it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | [optional] [default to undefined]
**record** | **string** | SPF record found on the domain, &#x60;null&#x60; when there is none. | [optional] [default to undefined]
**is_valid** | **boolean** | &#x60;false&#x60; whenever &#x60;errors&#x60; is not empty. | [optional] [default to undefined]
**total_lookups** | **number** | DNS lookups the record needs. | [optional] [default to undefined]
**lookup_limit** | **number** | Most DNS lookups SPF allows. | [optional] [default to undefined]
**errors** | [**Array&lt;ReachV1ProfilesDomainsSpfFindingResource&gt;**](ReachV1ProfilesDomainsSpfFindingResource.md) | Problems that make SPF fail. | [optional] [default to undefined]
**warnings** | [**Array&lt;ReachV1ProfilesDomainsSpfFindingResource&gt;**](ReachV1ProfilesDomainsSpfFindingResource.md) | Problems that do not make SPF fail yet. | [optional] [default to undefined]
**tree** | [**ReachV1ProfilesDomainsSpfTreeNodeResource**](ReachV1ProfilesDomainsSpfTreeNodeResource.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ReachV1ProfilesDomainsSpfStatusResource } from '@hostinger/sdk';

const instance: ReachV1ProfilesDomainsSpfStatusResource = {
    domain,
    record,
    is_valid,
    total_lookups,
    lookup_limit,
    errors,
    warnings,
    tree,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
