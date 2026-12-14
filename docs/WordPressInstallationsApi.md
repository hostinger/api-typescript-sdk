# WordPressInstallationsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**checkIfWordPressInstallationsAreValidV1**](#checkifwordpressinstallationsarevalidv1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations/check-is-valid | Check if WordPress installations are valid|
|[**deleteWordPressInstallationV1**](#deletewordpressinstallationv1) | **DELETE** /api/hosting/v1/accounts/{username}/wordpress/{software} | Delete WordPress installation|
|[**deleteWordPressInstallationV2**](#deletewordpressinstallationv2) | **DELETE** /api/hosting/v2/accounts/{username}/wordpress/{software} | Delete WordPress installation|
|[**detectWordPressInstallationsV1**](#detectwordpressinstallationsv1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations/detect | Detect WordPress installations|
|[**getInstallationJWTTokenV1**](#getinstallationjwttokenv1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/jwt-token | Get installation JWT token|
|[**importWordPressWebsiteV1**](#importwordpresswebsitev1) | **POST** /api/hosting/v1/accounts/{username}/websites/{domain}/wordpress/import | Import WordPress website|
|[**installWordPressV1**](#installwordpressv1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/installations | Install WordPress|
|[**listAvailableWordPressCoreUpdatesV1**](#listavailablewordpresscoreupdatesv1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/updates | List available WordPress core updates|
|[**listWordPressInstallationsV1**](#listwordpressinstallationsv1) | **GET** /api/hosting/v1/wordpress/installations | List WordPress installations|
|[**resetWordPressSiteURLV1**](#resetwordpresssiteurlv1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url/reset | Reset WordPress site URL|
|[**showWordPressCoreVersionV1**](#showwordpresscoreversionv1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/version | Show WordPress core version|
|[**showWordPressSiteURLV1**](#showwordpresssiteurlv1) | **GET** /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url | Show WordPress site URL|
|[**updateWordPressCoreV1**](#updatewordpresscorev1) | **POST** /api/hosting/v1/accounts/{username}/wordpress/{software}/update | Update WordPress core|

# **checkIfWordPressInstallationsAreValidV1**
> Array<WordPressV1InstallationsCheckIsValidResultResource> checkIfWordPressInstallationsAreValidV1(wordPressV1InstallationsCheckIsValidRequest)

Check whether one or more WordPress installations are valid. An installation is valid when WordPress core is intact: its files are present and WordPress loads with plugins and themes skipped.  An error in a plugin or theme does not make an installation invalid, so a website that answers with an error can still be valid. To look for such an error, read the website\'s error log with GET /api/hosting/v1/accounts/{username}/websites/{domain}/error-logs.  Provide the WordPress installation (software) identifiers in the body. They can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration,
    WordPressV1InstallationsCheckIsValidRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let wordPressV1InstallationsCheckIsValidRequest: WordPressV1InstallationsCheckIsValidRequest; //

const { status, data } = await apiInstance.checkIfWordPressInstallationsAreValidV1(
    username,
    wordPressV1InstallationsCheckIsValidRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1InstallationsCheckIsValidRequest** | **WordPressV1InstallationsCheckIsValidRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


### Return type

**Array<WordPressV1InstallationsCheckIsValidResultResource>**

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

# **deleteWordPressInstallationV1**
> CommonSuccessEmptyResource deleteWordPressInstallationV1(wordPressV1InstallationsDeleteInstallationRequest)

Deprecated: use `DELETE /api/hosting/v2/accounts/{username}/wordpress/{software}` instead.  Delete the specified WordPress installation, with optional file and database removal. This removes all associated components including plugins, themes, staging websites and any other related data.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration,
    WordPressV1InstallationsDeleteInstallationRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1InstallationsDeleteInstallationRequest: WordPressV1InstallationsDeleteInstallationRequest; //

const { status, data } = await apiInstance.deleteWordPressInstallationV1(
    username,
    software,
    wordPressV1InstallationsDeleteInstallationRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1InstallationsDeleteInstallationRequest** | **WordPressV1InstallationsDeleteInstallationRequest**|  | |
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

# **deleteWordPressInstallationV2**
> HostingV1JobsAcceptedJobResource deleteWordPressInstallationV2(wordPressV1InstallationsDeleteInstallationRequest)

Delete the specified WordPress installation, with optional file and database removal. This removes all associated components including plugins, themes, staging websites and any other related data.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: the 202 response means the deletion is queued, not finished, and returns a `job_id`. Poll `Get job status` with it every few seconds until `status` is `succeeded`, or `failed` with the reason in `error.message`.  Returns 409 with a `job_id` while a deletion of the same installation is already queued or running. Poll that job until it finishes, then retry the request.  The deletion job fails if another change to the installation, such as a core update, is still running. Wait for that job to finish, then retry the deletion.

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration,
    WordPressV1InstallationsDeleteInstallationRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1InstallationsDeleteInstallationRequest: WordPressV1InstallationsDeleteInstallationRequest; //

const { status, data } = await apiInstance.deleteWordPressInstallationV2(
    username,
    software,
    wordPressV1InstallationsDeleteInstallationRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1InstallationsDeleteInstallationRequest** | **WordPressV1InstallationsDeleteInstallationRequest**|  | |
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

# **detectWordPressInstallationsV1**
> CommonSuccessEmptyResource detectWordPressInstallationsV1()

Trigger a background scan to detect WordPress installations for the account.  This operation is asynchronous: a successful response only means the scan has been queued. Poll GET /api/hosting/v1/wordpress/installations to fetch the detected installations once the scan completes.

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)

const { status, data } = await apiInstance.detectWordPressInstallationsV1(
    username
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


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
|**200** | Success empty response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getInstallationJWTTokenV1**
> WordPressV1InstallationsJwtTokenResource getInstallationJWTTokenV1()

Return a JWT token used to authenticate requests against the specified WordPress installation, including its MCP (Model Context Protocol) endpoint.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)

const { status, data } = await apiInstance.getInstallationJWTTokenV1(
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

**WordPressV1InstallationsJwtTokenResource**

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

# **importWordPressWebsiteV1**
> CommonSuccessEmptyResource importWordPressWebsiteV1(wordPressV1InstallationsImportWordPressRequest)

Import WordPress website to the specified domain.  WARNING: this overwrites the website\'s existing contents and cannot be undone — verify this is intended before calling this endpoint.  This endpoint allows you to import a WordPress website from archive and database files that have been uploaded to the website\'s directory.

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration,
    WordPressV1InstallationsImportWordPressRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let domain: string; //Domain name (default to undefined)
let wordPressV1InstallationsImportWordPressRequest: WordPressV1InstallationsImportWordPressRequest; //

const { status, data } = await apiInstance.importWordPressWebsiteV1(
    username,
    domain,
    wordPressV1InstallationsImportWordPressRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1InstallationsImportWordPressRequest** | **WordPressV1InstallationsImportWordPressRequest**|  | |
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

# **installWordPressV1**
> CommonSuccessEmptyResource installWordPressV1(wordPressV1InstallationsInstallWordPressRequest)

Install WordPress on an existing website.  The website must already exist before calling this endpoint. To create a new website first, use POST /api/hosting/v1/orders/{order_id}/onboardings (`hosting_websites_create`) and poll GET /api/hosting/v1/onboardings (`hosting_websites_list-setups`) with the `domain` filter until its `status` is `completed`.  Send `type: headless` to turn a headless website (for example one created by `hosting_websites_create` with `type: headless_empty`) into a headless WordPress website: WordPress is installed into the `cms` directory with the Hostinger headless MU plugin and the website is marked as a headless WordPress website. `directory` is not allowed with it. The target website must be an empty headless website (`headless_empty`): the headless install rewrites the root `.htaccess`, so any other website, including a headless website that already has WordPress or a PocketBase backend, is rejected with 422. To replace a PocketBase backend with WordPress, delete it first with `Delete PocketBase backend`.  When `overwrite` is false (the default), the target directory (the document root, `directory` inside it, or `cms` for `type: headless`) must be empty: a directory holding any file other than Hostinger\'s placeholder `default.php` is rejected with 422, with the error under `errors.directory`. A directory that does not exist yet counts as empty and is created by the install.  WARNING: `overwrite: true` replaces the directory\'s existing files, including an existing WordPress site, and cannot be undone. Before sending it, check GET /api/hosting/v1/wordpress/installations (`wordpress_installations_list`) filtered by username and domain to make sure nothing there needs to be kept.  This operation is asynchronous: a successful response only means the install job has been queued, not that WordPress is ready. Installation typically takes 1-2 minutes. Poll GET /api/hosting/v1/wordpress/installations (`wordpress_installations_list`) filtered by username and domain to track progress. When the installation appears in that list, WordPress is ready.  Returns 422 when the account already uses all the databases its plan allows, unless `database.name` is an existing database on the account.

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration,
    WordPressV1InstallationsInstallWordPressRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let wordPressV1InstallationsInstallWordPressRequest: WordPressV1InstallationsInstallWordPressRequest; //

const { status, data } = await apiInstance.installWordPressV1(
    username,
    wordPressV1InstallationsInstallWordPressRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1InstallationsInstallWordPressRequest** | **WordPressV1InstallationsInstallWordPressRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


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

# **listAvailableWordPressCoreUpdatesV1**
> Array<WordPressV1InstallationsUpdateResource> listAvailableWordPressCoreUpdatesV1()

List available WordPress core updates for the specified installation.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)

const { status, data } = await apiInstance.listAvailableWordPressCoreUpdatesV1(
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

**Array<WordPressV1InstallationsUpdateResource>**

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

# **listWordPressInstallationsV1**
> Array<WordPressV1InstallationsWordPressInstallationResource> listWordPressInstallationsV1()

List WordPress installations on shared and cloud web hosting accounts (the `/api/hosting/v1` family, identified by `username`) accessible to the authenticated client.  Agency Plan websites are not included. To work with WordPress on an Agency Plan website, list them with GET /api/agency-hosting/v1/websites?website_types=wordpress and read their details with GET /api/agency-hosting/v1/websites/{website_uid}/wordpress/settings. An account that only has Agency Plan websites receives an empty list from this endpoint.  Use this endpoint to discover existing WordPress installations and to poll for installation status after calling the install endpoint. When a newly requested installation appears in this list, WordPress is ready. Filter by username and domain to narrow results to a specific website.  Each installation includes a `valid` flag and, when invalid, a `validationError` describing why.

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Filter by hosting account username (optional) (default to undefined)
let domain: string; //Filter by domain name (case-insensitive substring match) (optional) (default to undefined)
let ownership: 'owned' | 'managed' | 'all'; //Filter by ownership type. Defaults to \"owned\". Use \"all\" to include both owned and managed installations. (optional) (default to undefined)

const { status, data } = await apiInstance.listWordPressInstallationsV1(
    username,
    domain,
    ownership
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Filter by hosting account username | (optional) defaults to undefined|
| **domain** | [**string**] | Filter by domain name (case-insensitive substring match) | (optional) defaults to undefined|
| **ownership** | [**&#39;owned&#39; | &#39;managed&#39; | &#39;all&#39;**]**Array<&#39;owned&#39; &#124; &#39;managed&#39; &#124; &#39;all&#39;>** | Filter by ownership type. Defaults to \&quot;owned\&quot;. Use \&quot;all\&quot; to include both owned and managed installations. | (optional) defaults to undefined|


### Return type

**Array<WordPressV1InstallationsWordPressInstallationResource>**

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

# **resetWordPressSiteURLV1**
> CommonSuccessEmptyResource resetWordPressSiteURLV1()

Resets the site URL of the WordPress installation: `site_url` and `home` are set to the domain and directory the installation is registered on. Use it when the site still links to another domain, for example after a domain change or a migration. It cannot be undone, so do not reset a site that is deliberately served from another domain. A disabled (suspended) account is refused.  When the old address is on another domain, it is also replaced across the database of the site. When the old address is on the domain of the installation and only its directory differs, the database content is left as it is. Nothing changes when neither of the two values is a valid URL.  The request is accepted and the reset runs afterwards; no result is returned. Confirm it after a minute or two with GET /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url: `site_url` and `home` then hold the domain and directory of the installation. If they have not changed after a few minutes, the reset did not apply and can be run again. That operation confirms the two values only: the database content is replaced after them and the outcome of that replacement is not reported.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)

const { status, data } = await apiInstance.resetWordPressSiteURLV1(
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

**CommonSuccessEmptyResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success empty response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **showWordPressCoreVersionV1**
> WordPressV1InstallationsVersionResource showWordPressCoreVersionV1()

Show the WordPress core version for the specified installation, along with known vulnerabilities affecting it.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)

const { status, data } = await apiInstance.showWordPressCoreVersionV1(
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

**WordPressV1InstallationsVersionResource**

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

# **showWordPressSiteURLV1**
> WordPressV1InstallationsSiteUrlResource showWordPressSiteURLV1()

Returns the addresses the WordPress installation is set to use: `site_url` and `home`. Compare both with the domain of the installation to find one that still points to another domain, for example after a domain change or a migration. Such an installation can be reset with POST /api/hosting/v1/accounts/{username}/wordpress/{software}/site-url/reset.  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)

const { status, data } = await apiInstance.showWordPressSiteURLV1(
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

**WordPressV1InstallationsSiteUrlResource**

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

# **updateWordPressCoreV1**
> HostingV1JobsAcceptedJobResource updateWordPressCoreV1(wordPressV1InstallationsUpdateInstallationRequest)

Update the WordPress core for the specified installation (minor update or a specific version).  Provide the WordPress installation (software) identifier in the path. It can be obtained from GET /api/hosting/v1/wordpress/installations (the `id` field).  This operation is asynchronous: the 202 response means the update is queued, not finished, and returns a `job_id`. Poll `Get job status` with it every few seconds until `status` is `succeeded`, or `failed` with the reason in `error.message`.  Returns 409 with a `job_id` while a core update of the same installation is already queued or running. Poll that job until it finishes, then retry the request.

### Example

```typescript
import {
    WordPressInstallationsApi,
    Configuration,
    WordPressV1InstallationsUpdateInstallationRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new WordPressInstallationsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let software: string; //WordPress installation (software) identifier (default to undefined)
let wordPressV1InstallationsUpdateInstallationRequest: WordPressV1InstallationsUpdateInstallationRequest; //

const { status, data } = await apiInstance.updateWordPressCoreV1(
    username,
    software,
    wordPressV1InstallationsUpdateInstallationRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **wordPressV1InstallationsUpdateInstallationRequest** | **WordPressV1InstallationsUpdateInstallationRequest**|  | |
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

