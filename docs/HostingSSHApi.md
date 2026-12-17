# HostingSSHApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addSSHKeyV1**](#addsshkeyv1) | **POST** /api/hosting/v1/accounts/{username}/ssh/keys | Add SSH key|
|[**deleteSSHKeyV1**](#deletesshkeyv1) | **DELETE** /api/hosting/v1/accounts/{username}/ssh/keys | Delete SSH key|
|[**disableSSHAccessV1**](#disablesshaccessv1) | **POST** /api/hosting/v1/accounts/{username}/ssh/disable | Disable SSH access|
|[**enableSSHAccessV1**](#enablesshaccessv1) | **POST** /api/hosting/v1/accounts/{username}/ssh/enable | Enable SSH access|
|[**getSSHAccessStatusV1**](#getsshaccessstatusv1) | **GET** /api/hosting/v1/accounts/{username}/ssh/status | Get SSH access status|
|[**listSSHKeysV1**](#listsshkeysv1) | **GET** /api/hosting/v1/accounts/{username}/ssh/keys | List SSH keys|

# **addSSHKeyV1**
> HostingV1SshSshKeyResource addSSHKeyV1(hostingV1SshAddSshKeyRequest)

Authorizes an SSH public key to log in to the hosting account over SSH and SFTP without a password, and returns the stored key. Confirm with the user before calling it, because whoever holds the matching private key gets shell access to the account and its files.  Send only the public key (one line, as in a `.pub` file). Never ask the user for, send or show a private key. Only ssh-ed25519, ecdsa-sha2-nistp256 and ssh-rsa of at least 3072 bits are accepted; DSA keys and shorter RSA keys are refused. Logging in with the key also needs SSH access to be on: check `Get SSH access status`.  Returns 422 when the key is not a valid or strong enough public key, when the account already has the same key or a key with the same name, on free trial plans, when the account is disabled and for demo accounts. Returns 404 when the hosting account does not exist or does not belong to the customer. Adding and deleting keys share one limit of 10 calls per minute per API client (429 above that).

### Example

```typescript
import {
    HostingSSHApi,
    Configuration,
    HostingV1SshAddSshKeyRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingSSHApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let hostingV1SshAddSshKeyRequest: HostingV1SshAddSshKeyRequest; //

const { status, data } = await apiInstance.addSSHKeyV1(
    username,
    hostingV1SshAddSshKeyRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **hostingV1SshAddSshKeyRequest** | **HostingV1SshAddSshKeyRequest**|  | |
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


### Return type

**HostingV1SshSshKeyResource**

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
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteSSHKeyV1**
> CommonSuccessEmptyResource deleteSSHKeyV1()

Removes an SSH public key from the hosting account, so it can no longer log in over SSH and SFTP. Confirm with the user before calling it, because anyone using that key, including the user, loses access with it.  Identify the key with the required `name` query parameter, exactly as returned by `List SSH keys`. When no key has that name the call succeeds and changes nothing, so list the keys first.  Returns 422 on free trial plans and for demo accounts. Returns 404 when the hosting account does not exist or does not belong to the customer. Adding and deleting keys share one limit of 10 calls per minute per API client (429 above that).

### Example

```typescript
import {
    HostingSSHApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingSSHApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)
let name: string; //Name of the key to delete, exactly as returned by `List SSH keys`. (default to undefined)

const { status, data } = await apiInstance.deleteSSHKeyV1(
    username,
    name
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|
| **name** | [**string**] | Name of the key to delete, exactly as returned by &#x60;List SSH keys&#x60;. | defaults to undefined|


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
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disableSSHAccessV1**
> CommonSuccessEmptyResource disableSSHAccessV1()

Turns off SSH access for the hosting account. SSH and SFTP logins to the account and running commands on it stop working until SSH is turned on again. Confirm with the user before calling it, because their own SSH and SFTP connections stop working too.  Check `Get SSH access status` first and skip the call when SSH is already off: a repeated call succeeds and applies the setting again. Turning SSH off closes an open terminal in hPanel.  Returns 422 on free trial plans and for demo accounts. Returns 404 when the hosting account does not exist or does not belong to the customer. Enabling and disabling share one limit of 10 calls per minute per API client (429 above that).

### Example

```typescript
import {
    HostingSSHApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingSSHApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)

const { status, data } = await apiInstance.disableSSHAccessV1(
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
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **enableSSHAccessV1**
> CommonSuccessEmptyResource enableSSHAccessV1()

Turns on SSH access for the hosting account. It allows SSH and SFTP logins to the account from the internet and running commands on it, and it stays on until it is turned off with `Disable SSH access` or in hPanel. Confirm with the user before calling it.  Check `Get SSH access status` first and skip the call when SSH is already on: a repeated call succeeds and applies the setting again. Turning SSH on closes an open terminal in hPanel.  Returns 422 when the hosting plan has no SSH access, on free trial plans, when the account is disabled and for demo accounts. Returns 404 when the hosting account does not exist or does not belong to the customer. Enabling and disabling share one limit of 10 calls per minute per API client (429 above that).

### Example

```typescript
import {
    HostingSSHApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingSSHApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)

const { status, data } = await apiInstance.enableSSHAccessV1(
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
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getSSHAccessStatusV1**
> HostingV1SshSshStatusResource getSSHAccessStatusV1()

Returns whether SSH access is turned on for the hosting account. While it is off, SSH and SFTP logins to the account and running commands on it do not work.  Use `Enable SSH access` and `Disable SSH access` to change it. Returns 404 when the hosting account does not exist or does not belong to the customer.

### Example

```typescript
import {
    HostingSSHApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingSSHApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)

const { status, data } = await apiInstance.getSSHAccessStatusV1(
    username
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


### Return type

**HostingV1SshSshStatusResource**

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

# **listSSHKeysV1**
> Array<HostingV1SshSshKeyResource> listSSHKeysV1()

Lists the SSH public keys that can log in to the hosting account over SSH and SFTP, with the name each key is deleted by. These are login keys for the account, not the deploy key of `Get Git SSH public key`.  Keys found on the server that were not added through hPanel or the API are listed too, named `Default-1`, `Default-2` and so on, with `created_at` null. Logging in with a key also needs SSH access to be on: check `Get SSH access status`.  Returns 404 when the hosting account does not exist or does not belong to the customer.

### Example

```typescript
import {
    HostingSSHApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingSSHApi(configuration);

let username: string; //Hosting account username, for example `u123456789`. Returned as `username` by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. (default to undefined)

const { status, data } = await apiInstance.listSSHKeysV1(
    username
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **username** | [**string**] | Hosting account username, for example &#x60;u123456789&#x60;. Returned as &#x60;username&#x60; by GET /api/hosting/v1/websites (null for a website that is not on a hosting account) and by GET /api/hosting/v1/wordpress/installations. | defaults to undefined|


### Return type

**Array<HostingV1SshSshKeyResource>**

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

