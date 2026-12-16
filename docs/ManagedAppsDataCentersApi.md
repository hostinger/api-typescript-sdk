# ManagedAppsDataCentersApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**listDataCentersV1**](#listdatacentersv1) | **GET** /api/managed-apps/v1/data-centers | List data centers|

# **listDataCentersV1**
> Array<ManagedAppsV1DataCenterDataCenterResource> listDataCentersV1()

Retrieve the complete list of data centers a Managed apps virtual machine can be set up in or moved to, ordered by name.  Use this endpoint to choose a location before setting up or moving a virtual machine.

### Example

```typescript
import {
    ManagedAppsDataCentersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsDataCentersApi(configuration);

const { status, data } = await apiInstance.listDataCentersV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<ManagedAppsV1DataCenterDataCenterResource>**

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

