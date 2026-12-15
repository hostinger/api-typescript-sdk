# ReachV1ProfilesDomainsVerificationsResource

Domain ownership verifications of the account, grouped by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pending** | [**Array&lt;ReachV1ProfilesDomainsDomainVerificationResource&gt;**](ReachV1ProfilesDomainsDomainVerificationResource.md) | Domains waiting for the customer to add the verification record. | [optional] [default to undefined]
**verified** | [**Array&lt;ReachV1ProfilesDomainsDomainVerificationResource&gt;**](ReachV1ProfilesDomainsDomainVerificationResource.md) | Domains whose ownership is verified. Connect them again to finish connecting. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1ProfilesDomainsVerificationsResource } from '@hostinger/sdk';

const instance: ReachV1ProfilesDomainsVerificationsResource = {
    pending,
    verified,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
