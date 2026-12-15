# ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | Verification type. Only &#x60;TXT&#x60; needs action from the customer. | [optional] [default to undefined]
**records** | **Array&lt;string&gt;** | For &#x60;TXT&#x60;, the value of the TXT record to add at the root of the domain. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner } from '@hostinger/sdk';

const instance: ReachV1ProfilesDomainsDomainVerificationResourceVerificationsInner = {
    type,
    records,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
