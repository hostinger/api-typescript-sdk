# WordPressObjectCacheApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**showMemcachedObjectCacheStatusV1**](#showmemcachedobjectcachestatusv1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/memcached/status | Show Memcached object cache status|
|[**toggleMemcachedObjectCacheV1**](#togglememcachedobjectcachev1) | **PATCH** /api/hosting/v1/accounts/{username}/wordpress/{software}/memcached/toggle | Toggle Memcached object cache|
|[**toggleMemcachedObjectCacheV2**](#togglememcachedobjectcachev2) | **PATCH** /api/hosting/v2/accounts/{username}/wordpress/{software}/memcached/toggle | Toggle Memcached object cache|

# **showMemcachedObjectCacheStatusV1**
> WordPressV1MemcachedMemcachedStatusResource showMemcachedObjectCacheStatusV1()

Show the Memcached object cache status for the specified WordPress installation.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressObjectCacheApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressObjectCacheApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)

const { status, data } = await apiInstance.showMemcachedObjectCacheStatusV1(
    username,
    software
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **software** | [**string**] | WordPress installation (software) identifier | defaults to undefined|


### Return type

**WordPressV1MemcachedMemcachedStatusResource**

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

# **toggleMemcachedObjectCacheV1**
> CommonSuccessEmptyResource toggleMemcachedObjectCacheV1(wordPressV1MemcachedToggleMemcachedRequest)

Deprecated: use `PATCH /api/hosting/v2/accounts/{username}/wordpress/{software}/memcached/toggle` instead.  Activate or deactivate the Memcached object cache for the specified WordPress installation, based on the `enabled` flag.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressObjectCacheApi,
    Configuration,
    WordPressV1MemcachedToggleMemcachedRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressObjectCacheApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1MemcachedToggleMemcachedRequest: WordPressV1MemcachedToggleMemcachedRequest; //

const { status, data } = await apiInstance.toggleMemcachedObjectCacheV1(
    username,
    software,
    wordPressV1MemcachedToggleMemcachedRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1MemcachedToggleMemcachedRequest** | **WordPressV1MemcachedToggleMemcachedRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **software** | [**string**] | WordPress installation (software) identifier | defaults to undefined|


### Return type

**CommonSuccessEmptyResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success empty response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **toggleMemcachedObjectCacheV2**
> HostingV1JobsAcceptedJobResource toggleMemcachedObjectCacheV2(wordPressV1MemcachedToggleMemcachedRequest)

Activate or deactivate the Memcached object cache for the specified WordPress installation, based on the `enabled` flag.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: the 202 response means the change is queued, not finished, and returns a `job_id`. Poll `Get job status` with it every few seconds until `status` is `succeeded`, or `failed` with the reason in `error.message`.  Returns 409 with a `job_id` while a Memcached change of the same installation is already queued or running. Poll that job until it finishes, then retry the request.

### Example

```typescript
import {
    WordPressObjectCacheApi,
    Configuration,
    WordPressV1MemcachedToggleMemcachedRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressObjectCacheApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1MemcachedToggleMemcachedRequest: WordPressV1MemcachedToggleMemcachedRequest; //

const { status, data } = await apiInstance.toggleMemcachedObjectCacheV2(
    username,
    software,
    wordPressV1MemcachedToggleMemcachedRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1MemcachedToggleMemcachedRequest** | **WordPressV1MemcachedToggleMemcachedRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **software** | [**string**] | WordPress installation (software) identifier | defaults to undefined|


### Return type

**HostingV1JobsAcceptedJobResource**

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
|**409** | Conflict response: the same operation is already queued or running. Poll &#x60;Get job status&#x60; with the returned &#x60;job_id&#x60; until it is &#x60;succeeded&#x60; or &#x60;failed&#x60;, then retry the request. When &#x60;job_id&#x60; is null, wait and retry the request. |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

