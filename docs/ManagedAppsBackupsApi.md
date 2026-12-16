# ManagedAppsBackupsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**listVirtualMachineBackupsV1**](#listvirtualmachinebackupsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/backups | List virtual machine backups|
|[**restoreVirtualMachineBackupV1**](#restorevirtualmachinebackupv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/backups/{backupId}/restore | Restore virtual machine backup|

# **listVirtualMachineBackupsV1**
> Array<ManagedAppsV1BackupBackupResource> listVirtualMachineBackupsV1()

Retrieve the backups of a Managed apps virtual machine, newest first: queued, running and completed ones, and failed or cancelled ones for two days.  Use the ID of a `completed` backup to restore it.

### Example

```typescript
import {
    ManagedAppsBackupsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsBackupsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let type: 'daily' | 'weekly'; //Only backups of this type (optional) (default to undefined)

const { status, data } = await apiInstance.listVirtualMachineBackupsV1(
    virtualMachineId,
    type
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **type** | [**&#39;daily&#39; | &#39;weekly&#39;**]**Array<&#39;daily&#39; &#124; &#39;weekly&#39;>** | Only backups of this type | (optional) defaults to undefined|


### Return type

**Array<ManagedAppsV1BackupBackupResource>**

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
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restoreVirtualMachineBackupV1**
> ManagedAppsV1ActionActionResource restoreVirtualMachineBackupV1()

Restore the disk of a Managed apps virtual machine to a backup. The disk goes back to the day the backup was taken: **every change made on the virtual machine since then is lost** and cannot be recovered. The snapshot of the virtual machine is deleted too, and the virtual machine restarts.  Only `completed` backups can be restored; any other answers 404. The virtual machine must be running, stopped or in error, with no unfinished actions.  Returns the restore action. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsBackupsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsBackupsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let backupId: number; //Backup ID (default to undefined)

const { status, data } = await apiInstance.restoreVirtualMachineBackupV1(
    virtualMachineId,
    backupId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **backupId** | [**number**] | Backup ID | defaults to undefined|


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

