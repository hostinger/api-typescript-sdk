# MailV1DomainsDomainOwnershipResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** | Registrable domain the ownership check applies to. DNS records must be added to this domain. | [optional] [default to undefined]
**is_verified** | **boolean** | Whether the domain is in your account or its ownership has been proven | [optional] [default to undefined]
**txt_record** | [**MailV1DomainsDomainOwnershipTxtRecordResource**](MailV1DomainsDomainOwnershipTxtRecordResource.md) |  | [optional] [default to undefined]
**nameservers** | **Array&lt;string&gt;** | Nameservers that prove ownership when the domain is pointed to them, as an alternative to the TXT record. Empty when the domain is verified. | [optional] [default to undefined]

## Example

```typescript
import { MailV1DomainsDomainOwnershipResource } from '@hostinger/sdk';

const instance: MailV1DomainsDomainOwnershipResource = {
    domain,
    is_verified,
    txt_record,
    nameservers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
