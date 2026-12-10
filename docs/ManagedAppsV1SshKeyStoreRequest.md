# ManagedAppsV1SshKeyStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keys** | **Array&lt;string&gt;** | SSH public key lines to add, each as in id_ed25519.pub: the type (ssh-ed25519, ecdsa-sha2-nistp256, ecdsa-sha2-nistp384 or ecdsa-sha2-nistp521), the base64 key and an optional comment. Never a private key | [default to undefined]

## Example

```typescript
import { ManagedAppsV1SshKeyStoreRequest } from '@hostinger/sdk';

const instance: ManagedAppsV1SshKeyStoreRequest = {
    keys,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
