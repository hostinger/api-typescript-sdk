# ManagedAppsSnapshotsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**deleteVirtualMachineSnapshotV1**](#deletevirtualmachinesnapshotv1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Delete virtual machine snapshot|
|[**getVirtualMachineSnapshotV1**](#getvirtualmachinesnapshotv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Get virtual machine snapshot|
|[**restoreVirtualMachineSnapshotV1**](#restorevirtualmachinesnapshotv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot/restore | Restore virtual machine snapshot|
|[**takeVirtualMachineSnapshotV1**](#takevirtualmachinesnapshotv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/snapshot | Take virtual machine snapshot|

# **deleteVirtualMachineSnapshotV1**
> ManagedAppsV1ActionActionResource deleteVirtualMachineSnapshotV1()

Delete the snapshot of a Managed apps virtual machine. A deleted snapshot cannot be restored.  Returns the delete action. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsSnapshotsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsSnapshotsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.deleteVirtualMachineSnapshotV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**ManagedAppsV1ActionActionResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getVirtualMachineSnapshotV1**
> ManagedAppsV1SnapshotSnapshotResource getVirtualMachineSnapshotV1()

Retrieve the snapshot of a Managed apps virtual machine. A virtual machine keeps one snapshot at most, for one day after it is taken.  Returns 404 when the virtual machine has no snapshot.

### Example

```typescript
import {
    ManagedAppsSnapshotsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsSnapshotsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.getVirtualMachineSnapshotV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**ManagedAppsV1SnapshotSnapshotResource**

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

# **restoreVirtualMachineSnapshotV1**
> ManagedAppsV1ActionActionResource restoreVirtualMachineSnapshotV1()

Restore the disk of a Managed apps virtual machine to its snapshot. **Every change made on the virtual machine since the snapshot was taken is lost** and cannot be recovered. The virtual machine restarts; the snapshot is kept.  Returns the restore action. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsSnapshotsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsSnapshotsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.restoreVirtualMachineSnapshotV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**ManagedAppsV1ActionActionResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **takeVirtualMachineSnapshotV1**
> ManagedAppsV1ActionActionResource takeVirtualMachineSnapshotV1()

Take a snapshot of the disk of a Managed apps virtual machine, to restore it to this point later. The snapshot is kept for one day.  **Taking a snapshot replaces the existing one**, which cannot be restored afterwards.  Returns the snapshot action. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsSnapshotsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsSnapshotsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.takeVirtualMachineSnapshotV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**ManagedAppsV1ActionActionResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

