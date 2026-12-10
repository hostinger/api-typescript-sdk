# ManagedAppsV1SshKeyDestroyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keys** | **Array&lt;string&gt;** | The &#x60;key&#x60; of each SSH key to remove, as the SSH key list returns it. Every line of that key on the virtual machine is removed, whatever its comment | [default to undefined]

## Example

```typescript
import { ManagedAppsV1SshKeyDestroyRequest } from '@hostinger/sdk';

const instance: ManagedAppsV1SshKeyDestroyRequest = {
    keys,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
