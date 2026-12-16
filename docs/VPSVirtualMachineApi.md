# VPSVirtualMachineApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getCPUUsageProcessSnapshotsV1**](#getcpuusageprocesssnapshotsv1) | **GET** /api/vps/v1/virtual-machines/{virtualMachineId}/cpu-usage-processes | Get CPU usage process snapshots|
|[**getMetricsV2**](#getmetricsv2) | **GET** /api/vps/v2/virtual-machines/{virtualMachineId}/metrics | Get metrics|
|[**getVirtualMachineDetailsV1**](#getvirtualmachinedetailsv1) | **GET** /api/vps/v1/virtual-machines/{virtualMachineId} | Get virtual machine details|
|[**getVirtualMachinesV1**](#getvirtualmachinesv1) | **GET** /api/vps/v1/virtual-machines | Get virtual machines|
|[**purchaseNewVirtualMachineV1**](#purchasenewvirtualmachinev1) | **POST** /api/vps/v1/virtual-machines | Purchase new virtual machine|
|[**recreateVirtualMachineV1**](#recreatevirtualmachinev1) | **POST** /api/vps/v1/virtual-machines/{virtualMachineId}/recreate | Recreate virtual machine|
|[**removeCPULimitV1**](#removecpulimitv1) | **DELETE** /api/vps/v1/virtual-machines/{virtualMachineId}/cpu-limit | Remove CPU limit|
|[**resetHostnameV1**](#resethostnamev1) | **DELETE** /api/vps/v1/virtual-machines/{virtualMachineId}/hostname | Reset hostname|
|[**restartVirtualMachineV1**](#restartvirtualmachinev1) | **POST** /api/vps/v1/virtual-machines/{virtualMachineId}/restart | Restart virtual machine|
|[**setHostnameV1**](#sethostnamev1) | **PUT** /api/vps/v1/virtual-machines/{virtualMachineId}/hostname | Set hostname|
|[**setNameserversV1**](#setnameserversv1) | **PUT** /api/vps/v1/virtual-machines/{virtualMachineId}/nameservers | Set nameservers|
|[**setPanelPasswordV1**](#setpanelpasswordv1) | **PUT** /api/vps/v1/virtual-machines/{virtualMachineId}/panel-password | Set panel password|
|[**setRootPasswordV1**](#setrootpasswordv1) | **PUT** /api/vps/v1/virtual-machines/{virtualMachineId}/root-password | Set root password|
|[**setupPurchasedVirtualMachineV1**](#setuppurchasedvirtualmachinev1) | **POST** /api/vps/v1/virtual-machines/{virtualMachineId}/setup | Setup purchased virtual machine|
|[**startVirtualMachineV1**](#startvirtualmachinev1) | **POST** /api/vps/v1/virtual-machines/{virtualMachineId}/start | Start virtual machine|
|[**stopVirtualMachineV1**](#stopvirtualmachinev1) | **POST** /api/vps/v1/virtual-machines/{virtualMachineId}/stop | Stop virtual machine|

# **getCPUUsageProcessSnapshotsV1**
> Array<VPSV1CpuUsageProcessCpuUsageProcessResource> getCPUUsageProcessSnapshotsV1()

Retrieve the processes recorded when a specified virtual machine reached high CPU usage.  Returns up to 3 latest snapshots from the last 30 days, newest first. A snapshot is recorded when the virtual machine hits high CPU usage (CPU limit applied, or the virtual machine stopped or suspended for CPU overuse). Processes of one snapshot share the same `created_at` and are ordered by CPU usage, highest first.  This is not live `ps` output, and long command lines are truncated. An empty list means no snapshot was recorded in the last 30 days.  Use this endpoint to find which processes caused a CPU limit.  400 `[VPS:2012]`: process snapshots are temporarily unavailable, retry later.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)

const { status, data } = await apiInstance.getCPUUsageProcessSnapshotsV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**Array<VPSV1CpuUsageProcessCpuUsageProcessResource>**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**400** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMetricsV2**
> VPSV2MetricsUsageMetricsResource getMetricsV2()

Retrieve time-series usage metrics for a specified virtual machine for the requested trailing period.  It includes the following metrics:  - CPU usage, including throttling - Memory usage - Disk usage - Bandwidth - Uptime - CPU limit  Use this endpoint to monitor VPS performance and resource utilization over time.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)
let period: 'daily' | 'weekly' | 'monthly' | '6months'; //Trailing time range: daily (5m resolution), weekly/monthly (1h), 6months (1d) (default to undefined)

const { status, data } = await apiInstance.getMetricsV2(
    virtualMachineId,
    period
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|
| **period** | [**&#39;daily&#39; | &#39;weekly&#39; | &#39;monthly&#39; | &#39;6months&#39;**]**Array<&#39;daily&#39; &#124; &#39;weekly&#39; &#124; &#39;monthly&#39; &#124; &#39;6months&#39;>** | Trailing time range: daily (5m resolution), weekly/monthly (1h), 6months (1d) | defaults to undefined|


### Return type

**VPSV2MetricsUsageMetricsResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getVirtualMachineDetailsV1**
> VPSV1VirtualMachineVirtualMachineResource getVirtualMachineDetailsV1()

Retrieve detailed information about a specified virtual machine.  Use this endpoint to view comprehensive VPS configuration and status.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)

const { status, data } = await apiInstance.getVirtualMachineDetailsV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1VirtualMachineVirtualMachineResource**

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

# **getVirtualMachinesV1**
> Array<VPSV1VirtualMachineVirtualMachineResource> getVirtualMachinesV1()

Retrieve all available virtual machines.  Use this endpoint to view available VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

const { status, data } = await apiInstance.getVirtualMachinesV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<VPSV1VirtualMachineVirtualMachineResource>**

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

# **purchaseNewVirtualMachineV1**
> BillingV1OrderVirtualMachineOrderResource purchaseNewVirtualMachineV1(vPSV1VirtualMachinePurchaseRequest)

Purchase and setup a new virtual machine.  If virtual machine setup fails for any reason, login to [hPanel](https://hpanel.hostinger.com/) and complete the setup manually.  If no payment method is provided, your default payment method will be used automatically.  If the response is `202 Accepted`, the payment is still being processed and the virtual machine was not set up. Login to [hPanel](https://hpanel.hostinger.com/) and complete the setup manually.  Use this endpoint to create new VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration,
    VPSV1VirtualMachinePurchaseRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let vPSV1VirtualMachinePurchaseRequest: VPSV1VirtualMachinePurchaseRequest; //

const { status, data } = await apiInstance.purchaseNewVirtualMachineV1(
    vPSV1VirtualMachinePurchaseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **vPSV1VirtualMachinePurchaseRequest** | **VPSV1VirtualMachinePurchaseRequest**|  | |


### Return type

**BillingV1OrderVirtualMachineOrderResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**202** | Payment is being processed, the order will complete asynchronously |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recreateVirtualMachineV1**
> VPSV1ActionActionResource recreateVirtualMachineV1(vPSV1VirtualMachineRecreateRequest)

Recreate a virtual machine from scratch.  The recreation process involves reinstalling the operating system and resetting the virtual machine to its initial state. Snapshots, if there are any, will be deleted.  ## Password Requirements Password will be checked against leaked password databases.  Requirements for the password are: - At least 12 characters long - At least one uppercase letter - At least one lowercase letter - At least one number - Is not leaked publicly  **This operation is irreversible and will result in the loss of all data stored on the virtual machine!**  Use this endpoint to completely rebuild VPS instances with fresh OS installation.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration,
    VPSV1VirtualMachineRecreateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)
let vPSV1VirtualMachineRecreateRequest: VPSV1VirtualMachineRecreateRequest; //

const { status, data } = await apiInstance.recreateVirtualMachineV1(
    virtualMachineId,
    vPSV1VirtualMachineRecreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **vPSV1VirtualMachineRecreateRequest** | **VPSV1VirtualMachineRecreateRequest**|  | |
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **removeCPULimitV1**
> CommonSuccessEmptyResource removeCPULimitV1()

Remove the CPU limit (throttling) applied to a specified virtual machine after sustained high CPU usage.  Only one manual removal is allowed per 7 days per virtual machine. Once that quota is used, the limit is lifted automatically after CPU usage stays well below the limit; no exact time can be given.  Use this endpoint to restore full CPU performance after fixing what caused the high CPU usage.  400 `[VPS:2057]`: no CPU limit is applied to the virtual machine. 400 `[VPS:2006]`: the manual removal was already used in the last 7 days.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)

const { status, data } = await apiInstance.removeCPULimitV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**CommonSuccessEmptyResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**400** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resetHostnameV1**
> VPSV1ActionActionResource resetHostnameV1()

Reset hostname and PTR record of a specified virtual machine to default value.  Use this endpoint to restore default hostname configuration for VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)

const { status, data } = await apiInstance.resetHostnameV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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

# **restartVirtualMachineV1**
> VPSV1ActionActionResource restartVirtualMachineV1()

Restart a specified virtual machine by fully stopping and starting it.  If the virtual machine was stopped, it will be started.  Use this endpoint to reboot VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)

const { status, data } = await apiInstance.restartVirtualMachineV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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

# **setHostnameV1**
> VPSV1ActionActionResource setHostnameV1(vPSV1VirtualMachineHostnameUpdateRequest)

Set hostname for a specified virtual machine.  Changing hostname does not update PTR record automatically. If you want your virtual machine to be reachable by a hostname,  you need to point your domain A/AAAA records to virtual machine IP as well.  Use this endpoint to configure custom hostnames for VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration,
    VPSV1VirtualMachineHostnameUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)
let vPSV1VirtualMachineHostnameUpdateRequest: VPSV1VirtualMachineHostnameUpdateRequest; //

const { status, data } = await apiInstance.setHostnameV1(
    virtualMachineId,
    vPSV1VirtualMachineHostnameUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **vPSV1VirtualMachineHostnameUpdateRequest** | **VPSV1VirtualMachineHostnameUpdateRequest**|  | |
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setNameserversV1**
> VPSV1ActionActionResource setNameserversV1(vPSV1VirtualMachineNameserversUpdateRequest)

Set nameservers for a specified virtual machine.  Be aware, that improper nameserver configuration can lead to the virtual machine being unable to resolve domain names.  Use this endpoint to configure custom DNS resolvers for VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration,
    VPSV1VirtualMachineNameserversUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)
let vPSV1VirtualMachineNameserversUpdateRequest: VPSV1VirtualMachineNameserversUpdateRequest; //

const { status, data } = await apiInstance.setNameserversV1(
    virtualMachineId,
    vPSV1VirtualMachineNameserversUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **vPSV1VirtualMachineNameserversUpdateRequest** | **VPSV1VirtualMachineNameserversUpdateRequest**|  | |
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setPanelPasswordV1**
> VPSV1ActionActionResource setPanelPasswordV1(vPSV1VirtualMachinePanelPasswordUpdateRequest)

Set panel password for a specified virtual machine.  If virtual machine does not use panel OS, the request will still be processed without any effect. Requirements for password are same as in the [recreate virtual machine endpoint](/#tag/vps-virtual-machine/POST/api/vps/v1/virtual-machines/{virtualMachineId}/recreate).  Use this endpoint to configure control panel access credentials for VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration,
    VPSV1VirtualMachinePanelPasswordUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)
let vPSV1VirtualMachinePanelPasswordUpdateRequest: VPSV1VirtualMachinePanelPasswordUpdateRequest; //

const { status, data } = await apiInstance.setPanelPasswordV1(
    virtualMachineId,
    vPSV1VirtualMachinePanelPasswordUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **vPSV1VirtualMachinePanelPasswordUpdateRequest** | **VPSV1VirtualMachinePanelPasswordUpdateRequest**|  | |
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setRootPasswordV1**
> VPSV1ActionActionResource setRootPasswordV1(vPSV1VirtualMachineRootPasswordUpdateRequest)

Set root password for a specified virtual machine.  Requirements for password are same as in the [recreate virtual machine endpoint](/#tag/vps-virtual-machine/POST/api/vps/v1/virtual-machines/{virtualMachineId}/recreate).  Use this endpoint to update administrator credentials for VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration,
    VPSV1VirtualMachineRootPasswordUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)
let vPSV1VirtualMachineRootPasswordUpdateRequest: VPSV1VirtualMachineRootPasswordUpdateRequest; //

const { status, data } = await apiInstance.setRootPasswordV1(
    virtualMachineId,
    vPSV1VirtualMachineRootPasswordUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **vPSV1VirtualMachineRootPasswordUpdateRequest** | **VPSV1VirtualMachineRootPasswordUpdateRequest**|  | |
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setupPurchasedVirtualMachineV1**
> VPSV1VirtualMachineVirtualMachineResource setupPurchasedVirtualMachineV1(vPSV1VirtualMachineSetupRequest)

Setup newly purchased virtual machine with `initial` state.  Use this endpoint to configure and initialize purchased VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration,
    VPSV1VirtualMachineSetupRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)
let vPSV1VirtualMachineSetupRequest: VPSV1VirtualMachineSetupRequest; //

const { status, data } = await apiInstance.setupPurchasedVirtualMachineV1(
    virtualMachineId,
    vPSV1VirtualMachineSetupRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **vPSV1VirtualMachineSetupRequest** | **VPSV1VirtualMachineSetupRequest**|  | |
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1VirtualMachineVirtualMachineResource**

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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **startVirtualMachineV1**
> VPSV1ActionActionResource startVirtualMachineV1()

Start a specified virtual machine.  If the virtual machine is already running, the request will still be processed without any effect.  Use this endpoint to power on stopped VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)

const { status, data } = await apiInstance.startVirtualMachineV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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

# **stopVirtualMachineV1**
> VPSV1ActionActionResource stopVirtualMachineV1()

Stop a specified virtual machine.  If the virtual machine is already stopped, the request will still be processed without any effect.  This is a compute-only power state change and does not affect billing. To stop future charges, disable auto-renewal on the owning subscription.  Use this endpoint to power off running VPS instances.

### Example

```typescript
import {
    VPSVirtualMachineApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new VPSVirtualMachineApi(configuration);

let virtualMachineId: number; //Virtual Machine ID (default to undefined)

const { status, data } = await apiInstance.stopVirtualMachineV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**number**] | Virtual Machine ID | defaults to undefined|


### Return type

**VPSV1ActionActionResource**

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

