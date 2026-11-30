# DomainsFoldersApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addDomainsToFolderV1**](#adddomainstofolderv1) | **POST** /api/domains/v1/folders/{folderId}/domains | Add domains to folder|
|[**createDomainFolderV1**](#createdomainfolderv1) | **POST** /api/domains/v1/folders | Create domain folder|
|[**deleteDomainFolderV1**](#deletedomainfolderv1) | **DELETE** /api/domains/v1/folders/{folderId} | Delete domain folder|
|[**getDomainFolderListV1**](#getdomainfolderlistv1) | **GET** /api/domains/v1/folders | Get domain folder list|
|[**removeDomainsFromFolderV1**](#removedomainsfromfolderv1) | **DELETE** /api/domains/v1/folders/{folderId}/domains | Remove domains from folder|
|[**updateDomainFolderV1**](#updatedomainfolderv1) | **PATCH** /api/domains/v1/folders/{folderId} | Update domain folder|

# **addDomainsToFolderV1**
> DomainsV1FolderFolderResource addDomainsToFolderV1(domainsV1FolderManageDomainsRequest)

Add domains to a domain folder.  A domain is in one of your folders at a time: adding it to this folder removes it from your other folders. Domains that are not in your portfolio are skipped.  Use this endpoint to group domains of the portfolio in a folder.

### Example

```typescript
import {
    DomainsFoldersApi,
    Configuration,
    DomainsV1FolderManageDomainsRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new DomainsFoldersApi(configuration);

let folderId: number; //Folder ID (default to undefined)
let domainsV1FolderManageDomainsRequest: DomainsV1FolderManageDomainsRequest; //

const { status, data } = await apiInstance.addDomainsToFolderV1(
    folderId,
    domainsV1FolderManageDomainsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainsV1FolderManageDomainsRequest** | **DomainsV1FolderManageDomainsRequest**|  | |
| **folderId** | [**number**] | Folder ID | defaults to undefined|


### Return type

**DomainsV1FolderFolderResource**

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

# **createDomainFolderV1**
> DomainsV1FolderFolderResource createDomainFolderV1(domainsV1FolderStoreRequest)

Create a domain folder.  Folder names are unique within an account, and an account can have up to 50 folders.  Use this endpoint to group domains in the portfolio.

### Example

```typescript
import {
    DomainsFoldersApi,
    Configuration,
    DomainsV1FolderStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new DomainsFoldersApi(configuration);

let domainsV1FolderStoreRequest: DomainsV1FolderStoreRequest; //

const { status, data } = await apiInstance.createDomainFolderV1(
    domainsV1FolderStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainsV1FolderStoreRequest** | **DomainsV1FolderStoreRequest**|  | |


### Return type

**DomainsV1FolderFolderResource**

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

# **deleteDomainFolderV1**
> CommonSuccessEmptyResource deleteDomainFolderV1()

Delete a domain folder.  The domains in the folder are not deleted; they are only removed from the folder.  Use this endpoint to remove folders that are no longer needed.

### Example

```typescript
import {
    DomainsFoldersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new DomainsFoldersApi(configuration);

let folderId: number; //Folder ID (default to undefined)

const { status, data } = await apiInstance.deleteDomainFolderV1(
    folderId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **folderId** | [**number**] | Folder ID | defaults to undefined|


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
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getDomainFolderListV1**
> Array<DomainsV1FolderFolderResource> getDomainFolderListV1()

Retrieve the domain folders of your account.  Use this endpoint to view how domains in the portfolio are organized.

### Example

```typescript
import {
    DomainsFoldersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new DomainsFoldersApi(configuration);

const { status, data } = await apiInstance.getDomainFolderListV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<DomainsV1FolderFolderResource>**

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

# **removeDomainsFromFolderV1**
> DomainsV1FolderFolderResource removeDomainsFromFolderV1(domainsV1FolderManageDomainsRequest)

Remove domains from a domain folder.  The domains stay in your portfolio. Domains that are not in the folder are skipped.  Use this endpoint to take domains out of a folder.

### Example

```typescript
import {
    DomainsFoldersApi,
    Configuration,
    DomainsV1FolderManageDomainsRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new DomainsFoldersApi(configuration);

let folderId: number; //Folder ID (default to undefined)
let domainsV1FolderManageDomainsRequest: DomainsV1FolderManageDomainsRequest; //

const { status, data } = await apiInstance.removeDomainsFromFolderV1(
    folderId,
    domainsV1FolderManageDomainsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainsV1FolderManageDomainsRequest** | **DomainsV1FolderManageDomainsRequest**|  | |
| **folderId** | [**number**] | Folder ID | defaults to undefined|


### Return type

**DomainsV1FolderFolderResource**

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

# **updateDomainFolderV1**
> DomainsV1FolderFolderResource updateDomainFolderV1(domainsV1FolderUpdateRequest)

Rename a domain folder or change its position in the folder list.  Only the fields sent are changed.  Use this endpoint to rename or reorder folders.

### Example

```typescript
import {
    DomainsFoldersApi,
    Configuration,
    DomainsV1FolderUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new DomainsFoldersApi(configuration);

let folderId: number; //Folder ID (default to undefined)
let domainsV1FolderUpdateRequest: DomainsV1FolderUpdateRequest; //

const { status, data } = await apiInstance.updateDomainFolderV1(
    folderId,
    domainsV1FolderUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainsV1FolderUpdateRequest** | **DomainsV1FolderUpdateRequest**|  | |
| **folderId** | [**number**] | Folder ID | defaults to undefined|


### Return type

**DomainsV1FolderFolderResource**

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

