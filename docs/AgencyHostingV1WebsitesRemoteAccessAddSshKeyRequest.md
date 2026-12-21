# AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name for the key, unique within the website. | [default to undefined]
**public_key** | **string** | SSH public key in OpenSSH format on one line, as in a &#x60;.pub&#x60; file: ssh-ed25519, ecdsa-sha2-nistp256 or ssh-rsa of at least 3072 bits. Never send a private key. | [default to undefined]

## Example

```typescript
import { AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest } from '@hostinger/sdk';

const instance: AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest = {
    name,
    public_key,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
