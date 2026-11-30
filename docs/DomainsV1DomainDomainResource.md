# DomainsV1DomainDomainResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | Domain ID | [optional] [default to undefined]
**domain** | **string** | Domain name, &#x60;null&#x60; when not claimed free domain | [optional] [default to undefined]
**type** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]
**expires_at** | **string** |  | [optional] [default to undefined]
**verification** | [**DomainsV1DomainDomainVerificationResource**](DomainsV1DomainDomainVerificationResource.md) |  | [optional] [default to undefined]
**folders** | [**Array&lt;DomainsV1DomainDomainFolderResource&gt;**](DomainsV1DomainDomainFolderResource.md) | Array of [&#x60;Domains.V1.Domain.DomainFolderResource&#x60;](#model/domainsv1domaindomainfolderresource) | [optional] [default to undefined]

## Example

```typescript
import { DomainsV1DomainDomainResource } from '@hostinger/sdk';

const instance: DomainsV1DomainDomainResource = {
    id,
    domain,
    type,
    status,
    created_at,
    expires_at,
    verification,
    folders,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
