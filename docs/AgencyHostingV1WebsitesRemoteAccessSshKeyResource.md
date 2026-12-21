# AgencyHostingV1WebsitesRemoteAccessSshKeyResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** | Unique identifier of the key. Pass it to &#x60;Delete website SSH key&#x60;. | [default to undefined]
**name** | **string** | Name of the key, unique within the website | [default to undefined]
**fingerprint** | **string** | SHA256 fingerprint of the public key | [default to undefined]
**created_at** | **string** | When the key was added | [default to undefined]

## Example

```typescript
import { AgencyHostingV1WebsitesRemoteAccessSshKeyResource } from '@hostinger/sdk';

const instance: AgencyHostingV1WebsitesRemoteAccessSshKeyResource = {
    uuid,
    name,
    fingerprint,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
