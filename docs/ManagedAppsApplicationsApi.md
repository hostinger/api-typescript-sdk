# ManagedAppsApplicationsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getApplicationSettingsV1**](#getapplicationsettingsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Get application settings|
|[**listApplicationsV1**](#listapplicationsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications | List applications|

# **getApplicationSettingsV1**
> ManagedAppsV1ApplicationApplicationSettingsResource getApplicationSettingsV1()

Read an installed app\'s docker-compose.yaml and current .env from its virtual machine. Only non-empty .env values whose key name contains TOKEN, KEY, SECRET or PASSWORD (in any letter case) come back as `__REDACTED__`. All other .env values and the whole docker-compose.yaml are returned as stored. The virtual machine must be running.  Use this endpoint to review an app\'s configuration before changing it.

### Example

```typescript
import {
    ManagedAppsApplicationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsApplicationsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let projectName: string; //Docker Compose project name of the installed app (default to undefined)

const { status, data } = await apiInstance.getApplicationSettingsV1(
    virtualMachineId,
    projectName
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **projectName** | [**string**] | Docker Compose project name of the installed app | defaults to undefined|


### Return type

**ManagedAppsV1ApplicationApplicationSettingsResource**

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

# **listApplicationsV1**
> Array<ManagedAppsV1ApplicationApplicationResource> listApplicationsV1()

Retrieve the complete list of apps installed on a Managed apps virtual machine, with their Docker Compose project name, state and catalog app.  Use this endpoint to find the `project_name` of an installed app.

### Example

```typescript
import {
    ManagedAppsApplicationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsApplicationsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.listApplicationsV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**Array<ManagedAppsV1ApplicationApplicationResource>**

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

