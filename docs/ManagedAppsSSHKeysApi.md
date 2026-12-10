# ManagedAppsSSHKeysApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addSSHKeysToVirtualMachineV1**](#addsshkeystovirtualmachinev1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | Add SSH keys to virtual machine|
|[**listSSHKeysOnVirtualMachineV1**](#listsshkeysonvirtualmachinev1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | List SSH keys on virtual machine|
|[**removeSSHKeysFromVirtualMachineV1**](#removesshkeysfromvirtualmachinev1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/ssh-keys | Remove SSH keys from virtual machine|

# **addSSHKeysToVirtualMachineV1**
> Array<ManagedAppsV1SshKeySshKeyResource> addSSHKeysToVirtualMachineV1(managedAppsV1SshKeyStoreRequest)

Add SSH public keys to the `root` user of a Managed apps virtual machine, so their owners can log in with `ssh root@<IP address>`. Adding a key grants root access, right away. Adding a key that is already there replaces its comment. If any key is invalid, nothing is added. RSA and DSA keys are refused. The virtual machine must be running.  Returns every SSH key on the virtual machine after the change.

### Example

```typescript
import {
    ManagedAppsSSHKeysApi,
    Configuration,
    ManagedAppsV1SshKeyStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsSSHKeysApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let managedAppsV1SshKeyStoreRequest: ManagedAppsV1SshKeyStoreRequest; //

const { status, data } = await apiInstance.addSSHKeysToVirtualMachineV1(
    virtualMachineId,
    managedAppsV1SshKeyStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1SshKeyStoreRequest** | **ManagedAppsV1SshKeyStoreRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**Array<ManagedAppsV1SshKeySshKeyResource>**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listSSHKeysOnVirtualMachineV1**
> Array<ManagedAppsV1SshKeySshKeyResource> listSSHKeysOnVirtualMachineV1()

Retrieve the SSH public keys that can log in as `root` on a Managed apps virtual machine, read from the virtual machine itself. Keys added by hand inside the virtual machine are listed too. The virtual machine must be running.

### Example

```typescript
import {
    ManagedAppsSSHKeysApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsSSHKeysApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.listSSHKeysOnVirtualMachineV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**Array<ManagedAppsV1SshKeySshKeyResource>**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **removeSSHKeysFromVirtualMachineV1**
> Array<ManagedAppsV1SshKeySshKeyResource> removeSSHKeysFromVirtualMachineV1(managedAppsV1SshKeyDestroyRequest)

Remove SSH public keys from the `root` user of a Managed apps virtual machine, so they can no longer log in. The change is immediate and cannot be undone; add the key again to restore access. Removing a key that is not there changes nothing. The virtual machine must be running.  Returns every SSH key left on the virtual machine.

### Example

```typescript
import {
    ManagedAppsSSHKeysApi,
    Configuration,
    ManagedAppsV1SshKeyDestroyRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsSSHKeysApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let managedAppsV1SshKeyDestroyRequest: ManagedAppsV1SshKeyDestroyRequest; //

const { status, data } = await apiInstance.removeSSHKeysFromVirtualMachineV1(
    virtualMachineId,
    managedAppsV1SshKeyDestroyRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1SshKeyDestroyRequest** | **ManagedAppsV1SshKeyDestroyRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**Array<ManagedAppsV1SshKeySshKeyResource>**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

