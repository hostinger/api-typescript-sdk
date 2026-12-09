# ManagedAppsApplicationsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**deleteApplicationV1**](#deleteapplicationv1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Delete application|
|[**getApplicationContainersV1**](#getapplicationcontainersv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/containers | Get application containers|
|[**getApplicationLogsV1**](#getapplicationlogsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/logs | Get application logs|
|[**getApplicationSettingsV1**](#getapplicationsettingsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName} | Get application settings|
|[**listApplicationsV1**](#listapplicationsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications | List applications|
|[**restartApplicationV1**](#restartapplicationv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/restart | Restart application|
|[**saveApplicationSettingsV1**](#saveapplicationsettingsv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/deploy | Save application settings|
|[**startApplicationV1**](#startapplicationv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/start | Start application|
|[**stopApplicationV1**](#stopapplicationv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/stop | Stop application|
|[**updateApplicationV1**](#updateapplicationv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/applications/{projectName}/update | Update application|

# **deleteApplicationV1**
> ManagedAppsV1ActionActionResource deleteApplicationV1()

Remove an installed app from its virtual machine with its containers, data volumes and project files, the .env included. The data cannot be restored. The virtual machine must be running.  Follow the returned action ID until it reaches `success` or `error`; the app is then gone from the installed apps.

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

const { status, data } = await apiInstance.deleteApplicationV1(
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

# **getApplicationContainersV1**
> Array<ManagedAppsV1ApplicationContainerResource> getApplicationContainersV1()

Read the state of every container of an installed app, such as `redis` restarting or the app `unhealthy`. The main service decides whether the app is ready; other services never fail an app action. The virtual machine must be running.  Use this endpoint to find which service keeps an app from working.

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

const { status, data } = await apiInstance.getApplicationContainersV1(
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

**Array<ManagedAppsV1ApplicationContainerResource>**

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

# **getApplicationLogsV1**
> Array<ManagedAppsV1ApplicationLogResource> getApplicationLogsV1()

Read the last 300 log lines of every container of an installed app, grouped by container and oldest first. When the logs are too large, a container keeps only its most recent lines behind a truncation notice; when Docker could not read them, an `[error]` item says why. The virtual machine must be running.  Use this endpoint to find out why an app does not start or misbehaves.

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

const { status, data } = await apiInstance.getApplicationLogsV1(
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

**Array<ManagedAppsV1ApplicationLogResource>**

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

# **restartApplicationV1**
> ManagedAppsV1ActionActionResource restartApplicationV1()

Restart an installed app\'s containers on its virtual machine. The containers are kept, so changes to the .env or images are not applied; save the settings or update the app for that. The virtual machine must be running.  The action finishes once the app is ready to use, which can take a few minutes. Follow it with the returned action ID until it reaches `success` or `error`.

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

const { status, data } = await apiInstance.restartApplicationV1(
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

# **saveApplicationSettingsV1**
> ManagedAppsV1ActionActionResource saveApplicationSettingsV1(managedAppsV1ApplicationSaveSettingsRequest)

Save an installed app\'s docker-compose.yaml, .env or both, and redeploy the app with them. Read both with Get application settings first and send each file whole, `__REDACTED__` values unchanged. The virtual machine must be running.  All containers are recreated, so the app is down for a few seconds; data volumes keep their data. Follow the returned action ID until it reaches `success` or `error`: on `error` the files are saved but the deploy failed, and the app\'s logs say why.

### Example

```typescript
import {
    ManagedAppsApplicationsApi,
    Configuration,
    ManagedAppsV1ApplicationSaveSettingsRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsApplicationsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let projectName: string; //Docker Compose project name of the installed app (default to undefined)
let managedAppsV1ApplicationSaveSettingsRequest: ManagedAppsV1ApplicationSaveSettingsRequest; //

const { status, data } = await apiInstance.saveApplicationSettingsV1(
    virtualMachineId,
    projectName,
    managedAppsV1ApplicationSaveSettingsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1ApplicationSaveSettingsRequest** | **ManagedAppsV1ApplicationSaveSettingsRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **projectName** | [**string**] | Docker Compose project name of the installed app | defaults to undefined|


### Return type

**ManagedAppsV1ActionActionResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **startApplicationV1**
> ManagedAppsV1ActionActionResource startApplicationV1()

Start an installed app\'s stopped containers on its virtual machine. The virtual machine must be running.  The action finishes once the app is ready to use, which can take a few minutes. Follow it with the returned action ID until it reaches `success` or `error`.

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

const { status, data } = await apiInstance.startApplicationV1(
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

# **stopApplicationV1**
> ManagedAppsV1ActionActionResource stopApplicationV1()

Stop an installed app\'s containers on its virtual machine. Files, the .env and data volumes are kept, and a stopped app stays stopped when the virtual machine restarts. The virtual machine must be running.  Follow the returned action ID until it reaches `success` or `error`.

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

const { status, data } = await apiInstance.stopApplicationV1(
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

# **updateApplicationV1**
> ManagedAppsV1ActionActionResource updateApplicationV1()

Pull the latest images of an installed app and recreate its containers. Settings are not changed, and services pinned to an image tag keep that tag. The virtual machine must be running.  Follow the returned action ID until it reaches `success` or `error`.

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

const { status, data } = await apiInstance.updateApplicationV1(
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

