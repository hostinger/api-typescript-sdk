# ManagedAppsVirtualMachinesApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getVirtualMachineMetricsV1**](#getvirtualmachinemetricsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/metrics | Get virtual machine metrics|
|[**getVirtualMachineV1**](#getvirtualmachinev1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId} | Get virtual machine|
|[**listVirtualMachinesV1**](#listvirtualmachinesv1) | **GET** /api/managed-apps/v1/virtual-machines | List virtual machines|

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

