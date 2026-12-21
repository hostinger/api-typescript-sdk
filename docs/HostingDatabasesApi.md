# HostingDatabasesApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**changeDatabasePasswordV1**](#changedatabasepasswordv1) | **PATCH** /api/hosting/v1/accounts/{username}/databases/{name}/change-password | Change database password|
|[**createAccountDatabaseV1**](#createaccountdatabasev1) | **POST** /api/hosting/v1/accounts/{username}/databases | Create account database|
|[**createDatabaseRemoteConnectionV1**](#createdatabaseremoteconnectionv1) | **POST** /api/hosting/v1/accounts/{username}/databases/{name}/remote-connections | Create database remote connection|
|[**deleteAccountDatabaseV1**](#deleteaccountdatabasev1) | **DELETE** /api/hosting/v1/accounts/{username}/databases/{name} | Delete account database|
|[**deleteDatabaseRemoteConnectionV1**](#deletedatabaseremoteconnectionv1) | **DELETE** /api/hosting/v1/accounts/{username}/databases/{name}/remote-connections | Delete database remote connection|
|[**getPhpMyAdminLinkV1**](#getphpmyadminlinkv1) | **GET** /api/hosting/v1/accounts/{username}/databases/{name}/phpmyadmin-link | Get phpMyAdmin link|
|[**listAccountDatabasesV1**](#listaccountdatabasesv1) | **GET** /api/hosting/v1/accounts/{username}/databases | List account databases|
|[**listDatabaseRemoteConnectionsV1**](#listdatabaseremoteconnectionsv1) | **GET** /api/hosting/v1/accounts/{username}/databases/remote-connections | List database remote connections|
|[**repairDatabaseV1**](#repairdatabasev1) | **PATCH** /api/hosting/v1/accounts/{username}/databases/{name}/repair | Repair database|
|[**setupWebsiteDatabaseV1**](#setupwebsitedatabasev1) | **POST** /api/hosting/v1/accounts/{username}/websites/{domain}/databases/setup | Setup website database|

# **changeDatabasePasswordV1**
> CommonSuccessEmptyResource changeDatabasePasswordV1(hostingV1DatabasesChangeDatabasePasswordRequest)

Changes the password for the specified database user.  The database name must be the full name returned by the list databases endpoint. WordPress installations that use this database get the new password written to their wp-config.php in the background, shortly after this call returns. This update is best effort and the response does not report its result, so check that each WordPress site still connects to the database. Any other website configuration that uses this database must be updated separately.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration,
    HostingV1DatabasesChangeDatabasePasswordRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let name: string; //Full database name as returned by the list databases endpoint. (default to undefined)
let hostingV1DatabasesChangeDatabasePasswordRequest: HostingV1DatabasesChangeDatabasePasswordRequest; //

const { status, data } = await apiInstance.changeDatabasePasswordV1(
    username,
    name,
    hostingV1DatabasesChangeDatabasePasswordRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **hostingV1DatabasesChangeDatabasePasswordRequest** | **HostingV1DatabasesChangeDatabasePasswordRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **name** | [**string**] | Full database name as returned by the list databases endpoint. | defaults to undefined|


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

# **createAccountDatabaseV1**
> CommonSuccessEmptyResource createAccountDatabaseV1(hostingV1DatabasesCreateDatabaseRequest)

Creates a database with a database user and password for the specified account.  The database name and user are automatically prefixed with the account username when needed.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration,
    HostingV1DatabasesCreateDatabaseRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let hostingV1DatabasesCreateDatabaseRequest: HostingV1DatabasesCreateDatabaseRequest; //

const { status, data } = await apiInstance.createAccountDatabaseV1(
    username,
    hostingV1DatabasesCreateDatabaseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **hostingV1DatabasesCreateDatabaseRequest** | **HostingV1DatabasesCreateDatabaseRequest**|  | |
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

# **createDatabaseRemoteConnectionV1**
> CommonSuccessEmptyResource createDatabaseRemoteConnectionV1(hostingV1DatabasesRemoteConnectionsCreateRemoteConnectionRequest)

Allows a remote host to connect to the specified database.  Provide an IPv4/IPv6 address, or \"%\" to allow any host. The database name must be the full name returned by the list databases endpoint. Database creation is synchronous, so a 404 here means no database with that name exists under the username, not that it is still being created.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration,
    HostingV1DatabasesRemoteConnectionsCreateRemoteConnectionRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let name: string; //Full database name as returned by the list databases endpoint. (default to undefined)
let hostingV1DatabasesRemoteConnectionsCreateRemoteConnectionRequest: HostingV1DatabasesRemoteConnectionsCreateRemoteConnectionRequest; //

const { status, data } = await apiInstance.createDatabaseRemoteConnectionV1(
    username,
    name,
    hostingV1DatabasesRemoteConnectionsCreateRemoteConnectionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **hostingV1DatabasesRemoteConnectionsCreateRemoteConnectionRequest** | **HostingV1DatabasesRemoteConnectionsCreateRemoteConnectionRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **name** | [**string**] | Full database name as returned by the list databases endpoint. | defaults to undefined|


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

# **deleteAccountDatabaseV1**
> CommonSuccessEmptyResource deleteAccountDatabaseV1()

Permanently deletes a database and its remote connections.  The database name must be the full name returned by the list databases endpoint.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let name: string; //Full database name as returned by the list databases endpoint. (default to undefined)

const { status, data } = await apiInstance.deleteAccountDatabaseV1(
    username,
    name
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **name** | [**string**] | Full database name as returned by the list databases endpoint. | defaults to undefined|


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

# **deleteDatabaseRemoteConnectionV1**
> CommonSuccessEmptyResource deleteDatabaseRemoteConnectionV1()

Permanently removes a remote-access rule, revoking the given host\'s remote access to the database.  Identify the rule with the required ip query parameter (the IPv4/IPv6 address, or \"%\", exactly as returned by the list remote connections endpoint). The database name must be the full name returned by the list databases endpoint.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let name: string; //Full database name as returned by the list databases endpoint. (default to undefined)
let ip: string; //Remote host to revoke: the IPv4/IPv6 address, or \"%\", exactly as returned by the list remote connections endpoint. (default to undefined)

const { status, data } = await apiInstance.deleteDatabaseRemoteConnectionV1(
    username,
    name,
    ip
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **name** | [**string**] | Full database name as returned by the list databases endpoint. | defaults to undefined|
| **ip** | [**string**] | Remote host to revoke: the IPv4/IPv6 address, or \&quot;%\&quot;, exactly as returned by the list remote connections endpoint. | defaults to undefined|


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

# **getPhpMyAdminLinkV1**
> HostingV1DatabasesPhpMyAdminLinkResource getPhpMyAdminLinkV1()

Returns a direct sign-on link to phpMyAdmin for the specified database.  Use this when a visual database interface is needed for SQL queries, imports, exports, or table management. The database name must be the full name returned by the list databases endpoint.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let name: string; //Full database name as returned by the list databases endpoint. (default to undefined)

const { status, data } = await apiInstance.getPhpMyAdminLinkV1(
    username,
    name
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **name** | [**string**] | Full database name as returned by the list databases endpoint. | defaults to undefined|


### Return type

**HostingV1DatabasesPhpMyAdminLinkResource**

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

# **listAccountDatabasesV1**
> HostingListAccountDatabasesV1200Response listAccountDatabasesV1()

Returns a paginated list of databases for the specified account.  Use the domain and is_assigned filters to find databases assigned to a specific domain.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let page: number; //Page number (optional) (default to undefined)
let perPage: number; //Number of items per page (optional) (default to 25)
let domain: string; //Return databases assigned to this domain or one of its subdomains or parked domains (exact domain match, not substring). Unassigned databases are included too unless is_assigned is true. (optional) (default to undefined)
let isAssigned: boolean; //When used with domain, return only databases assigned to that domain. (optional) (default to undefined)
let search: string; //Search databases by name, user, or creation date. (optional) (default to undefined)

const { status, data } = await apiInstance.listAccountDatabasesV1(
    username,
    page,
    perPage,
    domain,
    isAssigned,
    search
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **page** | [**number**] | Page number | (optional) defaults to undefined|
| **perPage** | [**number**] | Number of items per page | (optional) defaults to 25|
| **domain** | [**string**] | Return databases assigned to this domain or one of its subdomains or parked domains (exact domain match, not substring). Unassigned databases are included too unless is_assigned is true. | (optional) defaults to undefined|
| **isAssigned** | [**boolean**] | When used with domain, return only databases assigned to that domain. | (optional) defaults to undefined|
| **search** | [**string**] | Search databases by name, user, or creation date. | (optional) defaults to undefined|


### Return type

**HostingListAccountDatabasesV1200Response**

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

# **listDatabaseRemoteConnectionsV1**
> Array<HostingV1DatabasesRemoteConnectionsRemoteConnectionResource> listDatabaseRemoteConnectionsV1()

Returns the remote-access rules for the specified account: the remote hosts (IPv4/IPv6 addresses, or \"%\" for any host) allowed to connect to the account databases.  Use the domain filter to only return rules for databases assigned to a specific domain.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let domain: string; //Filter remote connections by the domain the database is assigned to. Rules for databases not assigned to any domain are always included. (optional) (default to undefined)

const { status, data } = await apiInstance.listDatabaseRemoteConnectionsV1(
    username,
    domain
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **domain** | [**string**] | Filter remote connections by the domain the database is assigned to. Rules for databases not assigned to any domain are always included. | (optional) defaults to undefined|


### Return type

**Array<HostingV1DatabasesRemoteConnectionsRemoteConnectionResource>**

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

# **repairDatabaseV1**
> CommonSuccessEmptyResource repairDatabaseV1()

Repairs corrupted database tables asynchronously.  Use when database errors, crashes, or corruption are reported. The database name must be the full name returned by the list databases endpoint.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let name: string; //Full database name as returned by the list databases endpoint. (default to undefined)

const { status, data } = await apiInstance.repairDatabaseV1(
    username,
    name
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **name** | [**string**] | Full database name as returned by the list databases endpoint. | defaults to undefined|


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

# **setupWebsiteDatabaseV1**
> HostingV1DatabasesWebsiteDatabaseResource setupWebsiteDatabaseV1()

Creates a new MySQL database for the website and writes its connection details into the website\'s environment variables, then restarts the application. The platform generates the password (and the database name and user, unless supplied). The password is never returned; the application reads it from the environment.  Written variables: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` and `DATABASE_URL` (`mysql://user:password@host:port/name`, user and password percent-encoded). Existing variables are kept. If the website already has any variable with one of these names the call fails with 422 and nothing is created; the `Replace Node.js environment variables` endpoint removes them.  After this call the variables are ordinary environment variables: the `Replace Node.js environment variables` endpoint changes or removes them like any other.  A restart is enough for apps that read environment variables at process start, such as Express or NestJS. Frameworks that bake variables into the build output (Next.js, `NEXT_PUBLIC_*`) see the new values only after a fresh build (`Start Node.js build` endpoint).  A password in the request is ignored; the platform always generates it. The optional `name` and `user` are identifiers, not secrets.

### Example

```typescript
import {
    HostingDatabasesApi,
    Configuration,
    HostingV1DatabasesSetupDatabaseRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingDatabasesApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let domain: string; //Domain name (default to undefined)
let hostingV1DatabasesSetupDatabaseRequest: HostingV1DatabasesSetupDatabaseRequest; // (optional)

const { status, data } = await apiInstance.setupWebsiteDatabaseV1(
    username,
    domain,
    hostingV1DatabasesSetupDatabaseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **hostingV1DatabasesSetupDatabaseRequest** | **HostingV1DatabasesSetupDatabaseRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **domain** | [**string**] | Domain name | defaults to undefined|


### Return type

**HostingV1DatabasesWebsiteDatabaseResource**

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

