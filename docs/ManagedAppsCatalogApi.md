# ManagedAppsCatalogApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getCatalogAppV1**](#getcatalogappv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/catalog/{catalogApplicationId} | Get catalog app|
|[**listCatalogAppsV1**](#listcatalogappsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/catalog | List catalog apps|

# **getCatalogAppV1**
> ManagedAppsV1CatalogCatalogApplicationDetailsResource getCatalogAppV1()

Retrieve a catalog app with the variables its .env takes. Each variable\'s `default` is the value generated for this virtual machine, such as a fresh access key, or the catalog default.  Use this endpoint to see which variables an app needs before deploying it.

### Example

```typescript
import {
    ManagedAppsCatalogApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsCatalogApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let catalogApplicationId: number; //Catalog app ID (default to undefined)

const { status, data } = await apiInstance.getCatalogAppV1(
    virtualMachineId,
    catalogApplicationId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **catalogApplicationId** | [**number**] | Catalog app ID | defaults to undefined|


### Return type

**ManagedAppsV1CatalogCatalogApplicationDetailsResource**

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

# **listCatalogAppsV1**
> Array<ManagedAppsV1CatalogCatalogApplicationResource> listCatalogAppsV1()

Retrieve the complete list of Managed apps catalog apps, ordered by name; the list is the same for every virtual machine.  Use this endpoint to choose an app and find its catalog app ID.

### Example

```typescript
import {
    ManagedAppsCatalogApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsCatalogApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.listCatalogAppsV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**Array<ManagedAppsV1CatalogCatalogApplicationResource>**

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

