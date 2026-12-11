# WordPressThemesApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**activateWordPressThemeV1**](#activatewordpressthemev1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/themes/activate | Activate WordPress theme|
|[**deployWordPressThemeV1**](#deploywordpressthemev1) | **POST** /api/hosting/v1/accounts/{username}/websites/{domain}/wordpress/themes/deploy | Deploy WordPress theme|
|[**deployWordPressThemeV2**](#deploywordpressthemev2) | **POST** /api/hosting/v2/accounts/{username}/websites/{domain}/wordpress/themes/deploy | Deploy WordPress theme|
|[**installWordPressThemeV1**](#installwordpressthemev1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/themes/install | Install WordPress theme|
|[**listInstalledWordPressThemesV1**](#listinstalledwordpressthemesv1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/themes | List installed WordPress themes|
|[**listWordPressThemesV1**](#listwordpressthemesv1) | **GET** /api/hosting/v1/wordpress/themes | List WordPress themes|
|[**uninstallWordPressThemesV1**](#uninstallwordpressthemesv1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/themes/uninstall | Uninstall WordPress themes|
|[**uninstallWordPressThemesV2**](#uninstallwordpressthemesv2) | **POST** /api/hosting/v2/accounts/{username}/wordpress/{software}/themes/uninstall | Uninstall WordPress themes|
|[**updateWordPressThemesV1**](#updatewordpressthemesv1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/themes/update | Update WordPress themes|

# **activateWordPressThemeV1**
> CommonSuccessEmptyResource activateWordPressThemeV1(wordPressV1ThemesActivateThemeRequest)

Activate an installed theme on a WordPress installation.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: a successful response only means the activation job has been queued.

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration,
    WordPressV1ThemesActivateThemeRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1ThemesActivateThemeRequest: WordPressV1ThemesActivateThemeRequest; //

const { status, data } = await apiInstance.activateWordPressThemeV1(
    username,
    software,
    wordPressV1ThemesActivateThemeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1ThemesActivateThemeRequest** | **WordPressV1ThemesActivateThemeRequest**|  | |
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

# **deployWordPressThemeV1**
> CommonSuccessEmptyResource deployWordPressThemeV1(wordPressV1ThemesDeployThemeRequest)

Deprecated: use `POST /api/hosting/v2/accounts/{username}/websites/{domain}/wordpress/themes/deploy` instead.  Deploy a WordPress theme from an already uploaded directory.  This endpoint allows you to deploy a WordPress theme that has been uploaded to the website\'s directory. The theme can be optionally activated after deployment.

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration,
    WordPressV1ThemesDeployThemeRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let domain: string; //Domain name (default to undefined)
let wordPressV1ThemesDeployThemeRequest: WordPressV1ThemesDeployThemeRequest; //

const { status, data } = await apiInstance.deployWordPressThemeV1(
    username,
    domain,
    wordPressV1ThemesDeployThemeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1ThemesDeployThemeRequest** | **WordPressV1ThemesDeployThemeRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **domain** | [**string**] | Domain name | defaults to undefined|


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
|**200** | Success response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deployWordPressThemeV2**
> HostingV1JobsAcceptedJobResource deployWordPressThemeV2(wordPressV1ThemesDeployThemeRequest)

Deploy a WordPress theme from an already uploaded directory.  This endpoint allows you to deploy a WordPress theme that has been uploaded to the website\'s directory. The theme can be optionally activated after deployment.  This operation is asynchronous: the 202 response means the deploy is queued, not finished, and returns a `job_id`. Poll `Get job status` with it every few seconds until `status` is `succeeded`, or `failed` with the reason in `error.message`.  Returns 409 with a `job_id` while a deploy of the same theme to the same website is already queued or running. Poll that job until it finishes, then retry the request.

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration,
    WordPressV1ThemesDeployThemeRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let domain: string; //Domain name (default to undefined)
let wordPressV1ThemesDeployThemeRequest: WordPressV1ThemesDeployThemeRequest; //

const { status, data } = await apiInstance.deployWordPressThemeV2(
    username,
    domain,
    wordPressV1ThemesDeployThemeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1ThemesDeployThemeRequest** | **WordPressV1ThemesDeployThemeRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **domain** | [**string**] | Domain name | defaults to undefined|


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

# **installWordPressThemeV1**
> CommonSuccessEmptyResource installWordPressThemeV1(wordPressV1ThemesInstallThemeRequest)

Install a theme on an existing WordPress installation.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  When the theme is one of the Hostinger themes (hostinger-blog, hostinger-affiliate-theme, hostinger-ai-theme), the optional `palette`, `layout`, and `font` fields are forwarded to the custom installer (defaults: palette1, layout1, default). For any other theme they are ignored.  This operation is asynchronous: a successful response only means the install job has been queued, not that the theme is ready.

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration,
    WordPressV1ThemesInstallThemeRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1ThemesInstallThemeRequest: WordPressV1ThemesInstallThemeRequest; //

const { status, data } = await apiInstance.installWordPressThemeV1(
    username,
    software,
    wordPressV1ThemesInstallThemeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1ThemesInstallThemeRequest** | **WordPressV1ThemesInstallThemeRequest**|  | |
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

# **listInstalledWordPressThemesV1**
> Array<WordPressV1ThemesInstalledThemeResource> listInstalledWordPressThemesV1()

List themes installed on a WordPress installation, including their status, available updates and known vulnerabilities.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)

const { status, data } = await apiInstance.listInstalledWordPressThemesV1(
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

**Array<WordPressV1ThemesInstalledThemeResource>**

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

# **listWordPressThemesV1**
> Array<WordPressV1ThemesThemeResource> listWordPressThemesV1()

List WordPress themes available to install.  Use the returned `slug` values with POST /api/hosting/v1/accounts/{username}/wordpress/{software}/themes/install.  To list the themes already installed on a WordPress installation, use GET /api/hosting/v1/accounts/{username}/wordpress/{software}/themes.

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let orderId: number; //Optionally scope themes to a specific order. (optional) (default to undefined)
let search: string; //Search term to match against theme names. (optional) (default to undefined)

const { status, data } = await apiInstance.listWordPressThemesV1(
    orderId,
    search
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **orderId** | [**number**] | Optionally scope themes to a specific order. | (optional) defaults to undefined|
| **search** | [**string**] | Search term to match against theme names. | (optional) defaults to undefined|


### Return type

**Array<WordPressV1ThemesThemeResource>**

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

# **uninstallWordPressThemesV1**
> CommonSuccessEmptyResource uninstallWordPressThemesV1(wordPressV1ThemesUninstallThemesRequest)

Deprecated: use `POST /api/hosting/v2/accounts/{username}/wordpress/{software}/themes/uninstall` instead.  Uninstall one or more themes from a WordPress installation.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: a successful response only means the uninstall job has been queued.

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration,
    WordPressV1ThemesUninstallThemesRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1ThemesUninstallThemesRequest: WordPressV1ThemesUninstallThemesRequest; //

const { status, data } = await apiInstance.uninstallWordPressThemesV1(
    username,
    software,
    wordPressV1ThemesUninstallThemesRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1ThemesUninstallThemesRequest** | **WordPressV1ThemesUninstallThemesRequest**|  | |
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

# **uninstallWordPressThemesV2**
> HostingV1JobsAcceptedJobResource uninstallWordPressThemesV2(wordPressV1ThemesUninstallThemesRequest)

Uninstall one or more themes from a WordPress installation.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: the 202 response means the uninstall is queued, not finished, and returns a `job_id`. Poll `Get job status` with it every few seconds until `status` is `succeeded`, or `failed` with the reason in `error.message`.  Returns 409 with a `job_id` while an uninstall of the same set of themes on the same installation is already queued or running. Poll that job until it finishes, then retry the request.

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration,
    WordPressV1ThemesUninstallThemesRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1ThemesUninstallThemesRequest: WordPressV1ThemesUninstallThemesRequest; //

const { status, data } = await apiInstance.uninstallWordPressThemesV2(
    username,
    software,
    wordPressV1ThemesUninstallThemesRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1ThemesUninstallThemesRequest** | **WordPressV1ThemesUninstallThemesRequest**|  | |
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

# **updateWordPressThemesV1**
> CommonSuccessEmptyResource updateWordPressThemesV1(wordPressV1ThemesUpdateThemesRequest)

Update one or more installed themes to their latest version on a WordPress installation.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: a successful response only means the update job has been queued.

### Example

```typescript
import {
    WordPressThemesApi,
    Configuration,
    WordPressV1ThemesUpdateThemesRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressThemesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1ThemesUpdateThemesRequest: WordPressV1ThemesUpdateThemesRequest; //

const { status, data } = await apiInstance.updateWordPressThemesV1(
    username,
    software,
    wordPressV1ThemesUpdateThemesRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1ThemesUpdateThemesRequest** | **WordPressV1ThemesUpdateThemesRequest**|  | |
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

