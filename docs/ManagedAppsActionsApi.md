# ManagedAppsActionsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getActionV1**](#getactionv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/actions/{actionId} | Get action|
|[**listActionsV1**](#listactionsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/actions | List actions|

# **getActionV1**
> ManagedAppsV1ActionActionResource getActionV1()

Retrieve one action run on a Managed apps virtual machine, with its state.  Use this endpoint to follow an action you started until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsActionsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsActionsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let actionId: number; //Action ID (default to undefined)

const { status, data } = await apiInstance.getActionV1(
    virtualMachineId,
    actionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **actionId** | [**number**] | Action ID | defaults to undefined|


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
|**200** | Success response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listActionsV1**
> ManagedAppsListActionsV1200Response listActionsV1()

Retrieve the actions run on a Managed apps virtual machine, such as setup, start, restart, app deploys and changes, newest first, 50 per page, each with its state.  Use this endpoint to see what happened to a virtual machine and whether its last change finished.

### Example

```typescript
import {
    ManagedAppsActionsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsActionsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let page: number; //Page number (optional) (default to undefined)

const { status, data } = await apiInstance.listActionsV1(
    virtualMachineId,
    page
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **page** | [**number**] | Page number | (optional) defaults to undefined|


### Return type

**ManagedAppsListActionsV1200Response**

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

