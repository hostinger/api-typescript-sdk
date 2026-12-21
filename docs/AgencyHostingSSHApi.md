# AgencyHostingSSHApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addWebsiteSSHKeyV1**](#addwebsitesshkeyv1) | **POST** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys | Add website SSH key|
|[**deleteWebsiteSSHKeyV1**](#deletewebsitesshkeyv1) | **DELETE** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys/{key_uuid} | Delete website SSH key|
|[**disableWebsiteSSHPasswordV1**](#disablewebsitesshpasswordv1) | **PATCH** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-password/disable | Disable website SSH password|
|[**enableWebsiteSSHPasswordV1**](#enablewebsitesshpasswordv1) | **PATCH** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-password/enable | Enable website SSH password|
|[**listWebsiteSSHKeysV1**](#listwebsitesshkeysv1) | **GET** /api/agency-hosting/v1/websites/{website_uid}/remote-access/ssh-keys | List website SSH keys|
|[**setWebsiteRemoteAccessModeV1**](#setwebsiteremoteaccessmodev1) | **PUT** /api/agency-hosting/v1/websites/{website_uid}/remote-access/mode | Set website remote access mode|

# **addWebsiteSSHKeyV1**
> AgencyHostingV1WebsitesRemoteAccessSshKeyResource addWebsiteSSHKeyV1(agencyHostingV1WebsitesRemoteAccessAddSshKeyRequest)

Authorizes an SSH public key to connect to the Agency Plan website over SSH and SFTP without a password, and returns the stored key. Confirm with the user before calling it, because whoever holds the matching private key gets shell access to the website and its files.  Send only the public key (one line, as in a `.pub` file). Never ask the user for, send or show a private key. Only ssh-ed25519, ecdsa-sha2-nistp256 and ssh-rsa of at least 3072 bits are accepted. Connecting with the key also needs remote access to be on: check `remote_access.mode` of `List Agency Plan websites`.  Returns 422 when the key is not a valid or strong enough public key, when the website already has the same key or a key with the same name, or already has 10 keys. Returns 403 when the website is suspended or locked.

### Example

```typescript
import {
    AgencyHostingSSHApi,
    Configuration,
    AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AgencyHostingSSHApi(configuration);

let websiteUid: string; //Agency Plan website UID (default to undefined)
let agencyHostingV1WebsitesRemoteAccessAddSshKeyRequest: AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest; //

const { status, data } = await apiInstance.addWebsiteSSHKeyV1(
    websiteUid,
    agencyHostingV1WebsitesRemoteAccessAddSshKeyRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agencyHostingV1WebsitesRemoteAccessAddSshKeyRequest** | **AgencyHostingV1WebsitesRemoteAccessAddSshKeyRequest**|  | |
| **websiteUid** | [**string**] | Agency Plan website UID | defaults to undefined|


### Return type

**AgencyHostingV1WebsitesRemoteAccessSshKeyResource**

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

# **deleteWebsiteSSHKeyV1**
> CommonSuccessEmptyResource deleteWebsiteSSHKeyV1()

Removes an SSH public key from the Agency Plan website, so it can no longer connect over SSH and SFTP. The website\'s other keys keep working. Confirm with the user before calling it, because anyone using that key, including the user, loses access with it.  Identify the key by its `uuid` from `List website SSH keys`. When the website has no key with that `uuid` the call succeeds and changes nothing.  Returns 403 when the website is suspended or locked.

### Example

```typescript
import {
    AgencyHostingSSHApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AgencyHostingSSHApi(configuration);

let websiteUid: string; //Agency Plan website UID (default to undefined)
let keyUuid: string; //UUID of the SSH key, as returned by `List website SSH keys`. (default to undefined)

const { status, data } = await apiInstance.deleteWebsiteSSHKeyV1(
    websiteUid,
    keyUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **websiteUid** | [**string**] | Agency Plan website UID | defaults to undefined|
| **keyUuid** | [**string**] | UUID of the SSH key, as returned by &#x60;List website SSH keys&#x60;. | defaults to undefined|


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

# **disableWebsiteSSHPasswordV1**
> CommonSuccessEmptyResource disableWebsiteSSHPasswordV1()

Turns off SSH and SFTP password login for the Agency Plan website, so only its SSH keys can connect. Remote access mode is not changed. Confirm with the user before calling it, because anyone connecting with the password, including the user, loses access that way.  Whether password login is on is `remote_access.ssh.is_password_enabled` of `List Agency Plan websites`.  Returns 403 when the website is suspended or locked.

### Example

```typescript
import {
    AgencyHostingSSHApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AgencyHostingSSHApi(configuration);

let websiteUid: string; //Agency Plan website UID (default to undefined)

const { status, data } = await apiInstance.disableWebsiteSSHPasswordV1(
    websiteUid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **websiteUid** | [**string**] | Agency Plan website UID | defaults to undefined|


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

# **enableWebsiteSSHPasswordV1**
> CommonSuccessEmptyResource enableWebsiteSSHPasswordV1(agencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest)

Turns on SSH and SFTP password login for the Agency Plan website and sets the password. SSH keys keep working alongside it. Confirm with the user before calling it: prefer SSH keys, and ask the user to type the password rather than making one up.  Whether password login is on is `remote_access.ssh.is_password_enabled` of `List Agency Plan websites`.  Returns 422 when the password is too weak or remote access mode is `off`. Returns 403 when the website is suspended or locked.

### Example

```typescript
import {
    AgencyHostingSSHApi,
    Configuration,
    AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AgencyHostingSSHApi(configuration);

let websiteUid: string; //Agency Plan website UID (default to undefined)
let agencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest: AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest; //

const { status, data } = await apiInstance.enableWebsiteSSHPasswordV1(
    websiteUid,
    agencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest** | **AgencyHostingV1WebsitesRemoteAccessEnableSshPasswordRequest**|  | |
| **websiteUid** | [**string**] | Agency Plan website UID | defaults to undefined|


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

# **listWebsiteSSHKeysV1**
> AgencyHostingListWebsiteSSHKeysV1200Response listWebsiteSSHKeysV1()

Lists the SSH public keys that can connect to the Agency Plan website over SSH and SFTP, with the name, SHA256 fingerprint and `uuid` each key is deleted by. The public key itself is never returned.  Connecting with a key also needs remote access to be on: `remote_access.mode` of `List Agency Plan websites` must not be `off`.

### Example

```typescript
import {
    AgencyHostingSSHApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AgencyHostingSSHApi(configuration);

let websiteUid: string; //Agency Plan website UID (default to undefined)
let page: number; //Page number (optional) (default to undefined)
let perPage: number; //Number of items per page (optional) (default to 25)

const { status, data } = await apiInstance.listWebsiteSSHKeysV1(
    websiteUid,
    page,
    perPage
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **websiteUid** | [**string**] | Agency Plan website UID | defaults to undefined|
| **page** | [**number**] | Page number | (optional) defaults to undefined|
| **perPage** | [**number**] | Number of items per page | (optional) defaults to 25|


### Return type

**AgencyHostingListWebsiteSSHKeysV1200Response**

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

# **setWebsiteRemoteAccessModeV1**
> CommonSuccessEmptyResource setWebsiteRemoteAccessModeV1(agencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest)

Sets how the Agency Plan website can be reached remotely: `off` closes SSH and SFTP, `sftp_only` allows file transfer only, and `ssh_and_sftp` allows shell and file transfer. Use `off` to close remote access once a deployment is done.  The current mode is `remote_access.mode` of `List Agency Plan websites`, so you can find websites left open and close them one by one. Setting the mode a website already has succeeds. Confirm with the user before turning access off, because their own SSH and SFTP connections stop working too. The SSH password setting is kept, so turning remote access back on restores it.  Returns 403 when the website is suspended or locked.

### Example

```typescript
import {
    AgencyHostingSSHApi,
    Configuration,
    AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AgencyHostingSSHApi(configuration);

let websiteUid: string; //Agency Plan website UID (default to undefined)
let agencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest: AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest; //

const { status, data } = await apiInstance.setWebsiteRemoteAccessModeV1(
    websiteUid,
    agencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **agencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest** | **AgencyHostingV1WebsitesRemoteAccessSetRemoteAccessModeRequest**|  | |
| **websiteUid** | [**string**] | Agency Plan website UID | defaults to undefined|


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

