# HostingBackupsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createAccountBackupV1**](#createaccountbackupv1) | **POST** /api/hosting/v1/accounts/{username}/backups | Create account backup|
|[**listAccountBackupRequestsV1**](#listaccountbackuprequestsv1) | **GET** /api/hosting/v1/accounts/{username}/backups/requests | List account backup requests|
|[**listAccountBackupRestoresV1**](#listaccountbackuprestoresv1) | **GET** /api/hosting/v1/accounts/{username}/backups/restores | List account backup restores|
|[**listBackupSnapshotsV1**](#listbackupsnapshotsv1) | **GET** /api/hosting/v1/accounts/{username}/backups/snapshots | List backup snapshots|
|[**restoreDatabaseFromBackupV1**](#restoredatabasefrombackupv1) | **POST** /api/hosting/v1/accounts/{username}/backups/restores/databases | Restore database from backup|
|[**restoreFilesFromBackupV1**](#restorefilesfrombackupv1) | **POST** /api/hosting/v1/accounts/{username}/backups/restores/files | Restore files from backup|

# **createAccountBackupV1**
> HostingV1BackupsBackupRequestResource createAccountBackupV1()

Requests a new backup of the whole hosting account: its files and databases. Use it to take a fresh backup before changing a website, such as updating WordPress or its plugins.  The backup is created in the background: the response returns right away with the backup request in `status: pending`. Poll GET /api/hosting/v1/accounts/{username}/backups/requests every minute or so and find the request by its `id`: it becomes `completed` with the `archive_id` of the new backup, or `failed` with the reason in `error`. Requests are listed for a few hours only.  Only one backup of an account can be created at a time: while one is pending the endpoint returns 409 with its `backup_request_id`; follow that request instead of retrying.  A backup cannot be requested within 24 hours of the previous manual backup, or within 1 hour of an automatic one: the endpoint then returns 429 with a `Retry-After` header giving the seconds to wait. Do not retry before then.  Returns 422 when the hosting plan does not include manual backups: they come with Business and higher plans, not with Starter, Premium or free trial plans. Provide the hosting account username in the path; it can be obtained from GET /api/hosting/v1/websites (the `username` field).

### Example

```typescript
import {
    HostingBackupsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingBackupsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)

const { status, data } = await apiInstance.createAccountBackupV1(
    username
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


### Return type

**HostingV1BackupsBackupRequestResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**409** | Conflict response: a backup of the account is already being created. Poll GET /api/hosting/v1/accounts/{username}/backups/requests for the returned &#x60;backup_request_id&#x60; until it is &#x60;completed&#x60; or &#x60;failed&#x60;. When &#x60;backup_request_id&#x60; is null, wait and list the requests. |  -  |
|**429** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listAccountBackupRequestsV1**
> Array<HostingV1BackupsBackupRequestResource> listAccountBackupRequestsV1()

Returns the recent backup requests of the hosting account, newest first. Use it to follow a backup requested with POST /api/hosting/v1/accounts/{username}/backups: find the request by its `id`. It stays `pending` while the backup is created, then becomes `completed` with the `archive_id` of the new backup, or `failed` with the reason in `error`.  Backups requested through this API have the type `create`. The list can also contain `download_prepare` requests, which follow a backup being prepared for download in hPanel.  Requests are listed for a few hours only; a request that no longer appears is not running.

### Example

```typescript
import {
    HostingBackupsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingBackupsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)

const { status, data } = await apiInstance.listAccountBackupRequestsV1(
    username
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


### Return type

**Array<HostingV1BackupsBackupRequestResource>**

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

# **listAccountBackupRestoresV1**
> Array<HostingV1BackupsBackupRestoreResource> listAccountBackupRestoresV1()

Returns the 10 most recent backup restores of the hosting account, newest first, in any status. Use it to check whether a restore is still `processing`, has `completed`, or has `failed`; a failed restore gives the reason in `error` and `error_code` when one was recorded. A restore of the account is running when any listed restore is `processing`.  Each restore says what it restored: `domain` for a website, `paths` for files and `database_name` for a database. Website and WordPress restores list their files and database steps under `children`, each with its own status.  Use `types` to list only restores of some types, e.g. `types=files,databases`.

### Example

```typescript
import {
    HostingBackupsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingBackupsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let types: Array<'files' | 'databases' | 'websites' | 'wordpress'>; //Filter by restore type, e.g. files,databases. Accepts a comma-separated list. When omitted, restores of every type are listed. (optional) (default to undefined)

const { status, data } = await apiInstance.listAccountBackupRestoresV1(
    username,
    types
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **types** | **Array<&#39;files&#39; &#124; &#39;databases&#39; &#124; &#39;websites&#39; &#124; &#39;wordpress&#39;>** | Filter by restore type, e.g. files,databases. Accepts a comma-separated list. When omitted, restores of every type are listed. | (optional) defaults to undefined|


### Return type

**Array<HostingV1BackupsBackupRestoreResource>**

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

# **listBackupSnapshotsV1**
> Array<HostingV1BackupsBackupSnapshotResource> listBackupSnapshotsV1()

Returns the snapshots of the hosting account\'s backups from the last 49 days, newest first. A backup is taken of the whole account at a point in time; each snapshot of it holds the files of the account or one database. Use it to tell which backups exist, of which type and from when.  Use `types` to list only snapshots of some types, e.g. `types=files,databases`. The list holds no download links.  To restore from a snapshot, pass its `archive_id` and `snapshot_id` to `Restore files from backup` or `Restore database from backup`.

### Example

```typescript
import {
    HostingBackupsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingBackupsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let types: Array<'files' | 'databases'>; //Filter by snapshot type, e.g. files,databases. Accepts a comma-separated list. When omitted, snapshots of every type are listed. (optional) (default to undefined)

const { status, data } = await apiInstance.listBackupSnapshotsV1(
    username,
    types
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **types** | **Array<&#39;files&#39; &#124; &#39;databases&#39;>** | Filter by snapshot type, e.g. files,databases. Accepts a comma-separated list. When omitted, snapshots of every type are listed. | (optional) defaults to undefined|


### Return type

**Array<HostingV1BackupsBackupSnapshotResource>**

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

# **restoreDatabaseFromBackupV1**
> HostingV1BackupsStartedBackupRestoreResource restoreDatabaseFromBackupV1(hostingV1BackupsRestoreDatabaseRequest)

Restores one database of the hosting account from a `databases` backup snapshot, replacing its current content. Everything written to the database since the snapshot (new posts, orders, users, settings) is lost. Confirm with the user before calling it: tell them which database will be restored and from which snapshot date.  It restores no files, so website files (themes, plugins, uploads, wp-config.php) stay as they are now. For a full website restore, also call `Restore files from backup`.  Take `archive_id` and `snapshot_id` of a `databases` snapshot from `List backup snapshots` (`types=databases`); `database_name` is that snapshot\'s `name` up to its first dot, e.g. `u123456789_wordpress`. A database that no longer exists is recreated only while the account is below its plan\'s database limit.  The restore runs in the background: the response returns right away with the restore `id`. Poll `List account backup restores` every minute or so and find the restore by that `id` until its status is `completed` or `failed` (with the reason in `error`). Do not start the restore again while it is `processing`.  Only one restore of an account can run at a time: while any restore is `processing` the endpoint returns 409. Returns 404 when the snapshot is not a `databases` snapshot of the account, and 422 when `database_name` does not match the snapshot, when the database limit is reached, for demo accounts and for accounts being transferred or removed. Files and database restores share one limit of 10 calls per minute (429 above that). Provide the hosting account username in the path; it can be obtained from GET /api/hosting/v1/websites (the `username` field).

### Example

```typescript
import {
    HostingBackupsApi,
    Configuration,
    HostingV1BackupsRestoreDatabaseRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingBackupsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let hostingV1BackupsRestoreDatabaseRequest: HostingV1BackupsRestoreDatabaseRequest; //

const { status, data } = await apiInstance.restoreDatabaseFromBackupV1(
    username,
    hostingV1BackupsRestoreDatabaseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **hostingV1BackupsRestoreDatabaseRequest** | **HostingV1BackupsRestoreDatabaseRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


### Return type

**HostingV1BackupsStartedBackupRestoreResource**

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
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**429** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restoreFilesFromBackupV1**
> HostingV1BackupsStartedBackupRestoreResource restoreFilesFromBackupV1(hostingV1BackupsRestoreFilesRequest)

Restores selected files and directories of the hosting account from a `files` backup snapshot, overwriting their current content. Changes made to those files since the snapshot are lost. Confirm with the user before calling it: tell them which paths will be restored and from which snapshot date.  It restores no database, so database content (WordPress posts, orders, users, settings) stays as it is now. For a full website restore, also call `Restore database from backup`.  Take `archive_id` and `snapshot_id` of a `files` snapshot from `List backup snapshots` (`types=files`). Each path starts with the account username, e.g. `u123456789/domains/example.com/public_html/`; directories end with `/`. The API cannot list a snapshot\'s contents, so pass only paths that existed when the snapshot was taken: a missing path fails the whole restore, and that shows only later as `failed` in `List account backup restores`.  The restore runs in the background: the response returns right away with the restore `id`. Poll `List account backup restores` every minute or so and find the restore by that `id` until its status is `completed` or `failed` (with the reason in `error`). Do not start the restore again while it is `processing`.  Only one restore of an account can run at a time: while any restore is `processing` the endpoint returns 409. Returns 404 when the snapshot is not a `files` snapshot of the account, and 422 for demo accounts and accounts being transferred or removed. Files and database restores share one limit of 10 calls per minute (429 above that). Provide the hosting account username in the path; it can be obtained from GET /api/hosting/v1/websites (the `username` field).

### Example

```typescript
import {
    HostingBackupsApi,
    Configuration,
    HostingV1BackupsRestoreFilesRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingBackupsApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let hostingV1BackupsRestoreFilesRequest: HostingV1BackupsRestoreFilesRequest; //

const { status, data } = await apiInstance.restoreFilesFromBackupV1(
    username,
    hostingV1BackupsRestoreFilesRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **hostingV1BackupsRestoreFilesRequest** | **HostingV1BackupsRestoreFilesRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


### Return type

**HostingV1BackupsStartedBackupRestoreResource**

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
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**429** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

