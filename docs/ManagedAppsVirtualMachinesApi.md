# ManagedAppsVirtualMachinesApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getVirtualMachineMetricsV1**](#getvirtualmachinemetricsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/metrics | Get virtual machine metrics|
|[**getVirtualMachineV1**](#getvirtualmachinev1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId} | Get virtual machine|
|[**listVirtualMachinesV1**](#listvirtualmachinesv1) | **GET** /api/managed-apps/v1/virtual-machines | List virtual machines|
|[**powerOnVirtualMachineV1**](#poweronvirtualmachinev1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/start | Power on virtual machine|
|[**recreateVirtualMachineInAnotherDataCenterV1**](#recreatevirtualmachineinanotherdatacenterv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/move | Recreate virtual machine in another data center|
|[**recreateVirtualMachineWithApplicationV1**](#recreatevirtualmachinewithapplicationv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/recreate | Recreate virtual machine with application|
|[**restartVirtualMachineWithoutShutdownV1**](#restartvirtualmachinewithoutshutdownv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/restart | Restart virtual machine without shutdown|
|[**setVirtualMachineRootPasswordV1**](#setvirtualmachinerootpasswordv1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/root-password | Set virtual machine root password|
|[**setupVirtualMachineV1**](#setupvirtualmachinev1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/setup | Setup virtual machine|

# **getVirtualMachineMetricsV1**
> ManagedAppsV1MetricsMetricsResource getVirtualMachineMetricsV1()

Retrieve CPU, memory, disk and network usage of a Managed apps virtual machine over a trailing period. A value is `null` when no data was collected for that interval.  Use this endpoint to check whether an app is short of CPU, memory or disk.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let period: 'daily' | 'weekly' | 'monthly' | '6months'; //Trailing time range: `daily` (last 24 hours, 10-minute points), `weekly` (last 7 days, 1-hour points), `monthly` (last 30 days, 1-hour points) or `6months` (last 180 days, 1-day points) (default to undefined)

const { status, data } = await apiInstance.getVirtualMachineMetricsV1(
    virtualMachineId,
    period
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **period** | [**&#39;daily&#39; | &#39;weekly&#39; | &#39;monthly&#39; | &#39;6months&#39;**]**Array<&#39;daily&#39; &#124; &#39;weekly&#39; &#124; &#39;monthly&#39; &#124; &#39;6months&#39;>** | Trailing time range: &#x60;daily&#x60; (last 24 hours, 10-minute points), &#x60;weekly&#x60; (last 7 days, 1-hour points), &#x60;monthly&#x60; (last 30 days, 1-hour points) or &#x60;6months&#x60; (last 180 days, 1-day points) | defaults to undefined|


### Return type

**ManagedAppsV1MetricsMetricsResource**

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

# **getVirtualMachineV1**
> ManagedAppsV1VirtualMachineVirtualMachineResource getVirtualMachineV1()

Retrieve a Managed apps virtual machine with its domains, IP addresses and installed apps.  Use this endpoint to follow the virtual machine `state` and `action_lock`.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.getVirtualMachineV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**ManagedAppsV1VirtualMachineVirtualMachineResource**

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

# **listVirtualMachinesV1**
> Array<ManagedAppsV1VirtualMachineVirtualMachineResource> listVirtualMachinesV1()

Retrieve the complete list of your Managed apps virtual machines, newest first, with their domains, IP addresses and installed apps. Virtual machines waiting for setup are included in the `initial` state, and destroyed ones stay listed in the `destroyed` state.  Use this endpoint to find a virtual machine and the app running on it.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

const { status, data } = await apiInstance.listVirtualMachinesV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<ManagedAppsV1VirtualMachineVirtualMachineResource>**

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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **powerOnVirtualMachineV1**
> ManagedAppsV1ActionActionResource powerOnVirtualMachineV1()

Start a stopped Managed apps virtual machine. Its apps start with it.  Returns the start action. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.powerOnVirtualMachineV1(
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

# **recreateVirtualMachineInAnotherDataCenterV1**
> ManagedAppsV1ActionActionResource recreateVirtualMachineInAnotherDataCenterV1(managedAppsV1VirtualMachineRecreateInDataCenterRequest)

Moves the virtual machine to another data center, for when it was set up in the wrong one. It is wiped and created again there: **its disk is erased, so the app\'s data and every file on it, the SSH keys, the root password and the snapshot are lost and cannot be restored.** The app is deployed again with its settings and compose file, without its data; **when the virtual machine is stopped or not answering, its app settings cannot be read and the app is removed instead.** The IP addresses change; the plan, hostname and temporary domain stay. Backups stay in the old data center: they cannot be restored after the move and are deleted after 9 days.  A virtual machine can be moved once every 30 days (error 2064); a move that ends in `error` does not count. Its `state` must be `running`, `stopped` or `error`. Take the data center ID from List data centers; the data center it already runs in, shown by Get virtual machine, and a data center without free capacity are refused.  Returns the move action. Follow it with its ID until it reaches `success` or `error`; the app deploy runs as a second action after it, listed in the virtual machine\'s actions.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration,
    ManagedAppsV1VirtualMachineRecreateInDataCenterRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let managedAppsV1VirtualMachineRecreateInDataCenterRequest: ManagedAppsV1VirtualMachineRecreateInDataCenterRequest; //

const { status, data } = await apiInstance.recreateVirtualMachineInAnotherDataCenterV1(
    virtualMachineId,
    managedAppsV1VirtualMachineRecreateInDataCenterRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1VirtualMachineRecreateInDataCenterRequest** | **ManagedAppsV1VirtualMachineRecreateInDataCenterRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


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

# **recreateVirtualMachineWithApplicationV1**
> ManagedAppsV1ActionActionResource recreateVirtualMachineWithApplicationV1(managedAppsV1VirtualMachineRecreateRequest)

Change the app of a Managed apps virtual machine: the virtual machine is wiped, booted again for the catalog app and the app is deployed. The IP addresses and the domain stay; every file, app and the snapshot on the virtual machine are removed and cannot be restored. Also works for the app it already runs.  Returns the recreate action. Follow it with its ID until it reaches `success` or `error`; the app deploy runs as a second action after it, listed in the virtual machine\'s actions.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration,
    ManagedAppsV1VirtualMachineRecreateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let managedAppsV1VirtualMachineRecreateRequest: ManagedAppsV1VirtualMachineRecreateRequest; //

const { status, data } = await apiInstance.recreateVirtualMachineWithApplicationV1(
    virtualMachineId,
    managedAppsV1VirtualMachineRecreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1VirtualMachineRecreateRequest** | **ManagedAppsV1VirtualMachineRecreateRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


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

# **restartVirtualMachineWithoutShutdownV1**
> ManagedAppsV1ActionActionResource restartVirtualMachineWithoutShutdownV1()

Restart a Managed apps virtual machine. This is a hard restart: the apps on it are not shut down first, so work they have not saved is lost. A stopped virtual machine is started.  Returns the restart action. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.restartVirtualMachineWithoutShutdownV1(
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

# **setVirtualMachineRootPasswordV1**
> ManagedAppsV1ActionActionResource setVirtualMachineRootPasswordV1(managedAppsV1VirtualMachineRootPasswordUpdateRequest)

Set the password of the `root` user on a Managed apps virtual machine. The virtual machine must be running. A password that does not meet the rules, or that appears in known data leaks, is refused before anything changes.  Returns the action that sets the password. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration,
    ManagedAppsV1VirtualMachineRootPasswordUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let managedAppsV1VirtualMachineRootPasswordUpdateRequest: ManagedAppsV1VirtualMachineRootPasswordUpdateRequest; //

const { status, data } = await apiInstance.setVirtualMachineRootPasswordV1(
    virtualMachineId,
    managedAppsV1VirtualMachineRootPasswordUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1VirtualMachineRootPasswordUpdateRequest** | **ManagedAppsV1VirtualMachineRootPasswordUpdateRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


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

# **setupVirtualMachineV1**
> ManagedAppsV1ActionActionResource setupVirtualMachineV1(managedAppsV1VirtualMachineSetupRequest)

Set up a new Managed apps virtual machine, one that is waiting for setup, in a data center. With a catalog app, the app is deployed once the virtual machine is running, settings the catalog generates are filled in, and the time zone comes from the data center.  Leave `catalog_application_id` out to get a virtual machine running Debian 13 with Docker and no app, to use over SSH; `environment` is refused without it. A catalog app can be deployed onto it later.  Returns the create action. Follow it with its ID until it reaches `success` or `error`; when an app is given, the app deploy runs as a second action after it, listed in the virtual machine\'s actions.

### Example

```typescript
import {
    ManagedAppsVirtualMachinesApi,
    Configuration,
    ManagedAppsV1VirtualMachineSetupRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsVirtualMachinesApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let managedAppsV1VirtualMachineSetupRequest: ManagedAppsV1VirtualMachineSetupRequest; //

const { status, data } = await apiInstance.setupVirtualMachineV1(
    virtualMachineId,
    managedAppsV1VirtualMachineSetupRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1VirtualMachineSetupRequest** | **ManagedAppsV1VirtualMachineSetupRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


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

