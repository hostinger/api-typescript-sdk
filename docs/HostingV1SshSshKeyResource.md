# HostingV1SshSshKeyResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name of the key, unique within the hosting account. Pass it to &#x60;Delete SSH key&#x60;. | [default to undefined]
**public_key** | **string** | SSH public key in OpenSSH format | [default to undefined]
**created_at** | **string** | When the key was added. Null for a key found on the server that was not added through hPanel or the API. | [default to undefined]

## Example

```typescript
import { HostingV1SshSshKeyResource } from '@hostinger/sdk';

const instance: HostingV1SshSshKeyResource = {
    name,
    public_key,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
