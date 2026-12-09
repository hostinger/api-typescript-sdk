# AIRouterAPIKeysApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createAIRouterAPIKeyV1**](#createairouterapikeyv1) | **POST** /api/ai-router/v1/keys | Create AI Router API key|
|[**deleteAIRouterAPIKeyV1**](#deleteairouterapikeyv1) | **DELETE** /api/ai-router/v1/keys/{keyId} | Delete AI Router API key|
|[**getAIRouterAPIKeysV1**](#getairouterapikeysv1) | **GET** /api/ai-router/v1/keys | Get AI Router API keys|
|[**revealAIRouterAPIKeyV1**](#revealairouterapikeyv1) | **GET** /api/ai-router/v1/keys/{keyId}/reveal | Reveal AI Router API key|
|[**rotateAIRouterAPIKeyV1**](#rotateairouterapikeyv1) | **POST** /api/ai-router/v1/keys/{keyId}/rotate | Rotate AI Router API key|
|[**setAIRouterAPIKeyLimitsV1**](#setairouterapikeylimitsv1) | **PATCH** /api/ai-router/v1/keys/{keyId} | Set AI Router API key limits|

# **createAIRouterAPIKeyV1**
> AIRouterV1KeyKeySecretResource createAIRouterAPIKeyV1(aIRouterV1KeyStoreRequest)

Create a new AI Router API key, optionally with daily and monthly spend caps in credits (1 credit = $0.01), blocked models and an expiry date.  The response contains the plaintext key in `api_key`. Store it securely: pass it as a Bearer token in the `Authorization` header of your AI Router requests. The first key of an account becomes its default key. An account can have up to 256 keys.  Use this endpoint to give an application or teammate its own key to the AI Router.

### Example

```typescript
import {
    AIRouterAPIKeysApi,
    Configuration,
    AIRouterV1KeyStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterAPIKeysApi(configuration);

let aIRouterV1KeyStoreRequest: AIRouterV1KeyStoreRequest; //

const { status, data } = await apiInstance.createAIRouterAPIKeyV1(
    aIRouterV1KeyStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **aIRouterV1KeyStoreRequest** | **AIRouterV1KeyStoreRequest**|  | |


### Return type

**AIRouterV1KeyKeySecretResource**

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

# **deleteAIRouterAPIKeyV1**
> CommonSuccessEmptyResource deleteAIRouterAPIKeyV1()

Delete a specified AI Router API key.  The key stops working immediately: every request made with it is rejected from then on. This cannot be undone, and a deleted key cannot be restored. Create a new key if you need access again.  Use this endpoint to revoke a key that is no longer needed or may have leaked.

### Example

```typescript
import {
    AIRouterAPIKeysApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterAPIKeysApi(configuration);

let keyId: number; //AI Router API key ID (default to undefined)

const { status, data } = await apiInstance.deleteAIRouterAPIKeyV1(
    keyId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keyId** | [**number**] | AI Router API key ID | defaults to undefined|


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
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAIRouterAPIKeysV1**
> Array<AIRouterV1KeyKeyResource> getAIRouterAPIKeysV1()

Retrieve all AI Router API keys of your account, newest first, with their spend caps, blocked models and expiry. Plaintext keys are never included; each key shows a masked version for display.  Use this endpoint to review the keys that can call the AI Router and the limits set on each.

### Example

```typescript
import {
    AIRouterAPIKeysApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterAPIKeysApi(configuration);

const { status, data } = await apiInstance.getAIRouterAPIKeysV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<AIRouterV1KeyKeyResource>**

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

# **revealAIRouterAPIKeyV1**
> AIRouterV1KeyKeySecretResource revealAIRouterAPIKeyV1()

Retrieve the plaintext value of a specified AI Router API key in `api_key`.  Returns 404 when the key does not exist or its plaintext value is not stored. A key without a stored plaintext value has `masked_api_key` set to `null` in the key list; rotate it to get a new plaintext value.  Use this endpoint to copy an existing key into another application or integration.

### Example

```typescript
import {
    AIRouterAPIKeysApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterAPIKeysApi(configuration);

let keyId: number; //AI Router API key ID (default to undefined)

const { status, data } = await apiInstance.revealAIRouterAPIKeyV1(
    keyId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keyId** | [**number**] | AI Router API key ID | defaults to undefined|


### Return type

**AIRouterV1KeyKeySecretResource**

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

# **rotateAIRouterAPIKeyV1**
> AIRouterV1KeyKeySecretResource rotateAIRouterAPIKeyV1()

Generate a new plaintext value for a specified AI Router API key, keeping its name, limits and ID.  The current key stops working immediately: every request made with it is rejected from then on. This cannot be undone, and the old key cannot be restored. The response contains the new plaintext key in `api_key`; update every application that used the old key.  Use this endpoint to replace a key that may have leaked.

### Example

```typescript
import {
    AIRouterAPIKeysApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterAPIKeysApi(configuration);

let keyId: number; //AI Router API key ID (default to undefined)

const { status, data } = await apiInstance.rotateAIRouterAPIKeyV1(
    keyId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keyId** | [**number**] | AI Router API key ID | defaults to undefined|


### Return type

**AIRouterV1KeyKeySecretResource**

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

# **setAIRouterAPIKeyLimitsV1**
> AIRouterV1KeyKeyResource setAIRouterAPIKeyLimitsV1(aIRouterV1KeyUpdateRequest)

Set the limits of a specified AI Router API key: its daily and monthly spend caps in credits (1 credit = $0.01), blocked models, expiry date, whether it is the default key and whether unsupported request parameters are stripped.  Only the fields you send are changed. Send `null` to clear a cap, the blocked models or the expiry. A key\'s name cannot be changed.  Use this endpoint to cap spending or restrict models on an existing key.

### Example

```typescript
import {
    AIRouterAPIKeysApi,
    Configuration,
    AIRouterV1KeyUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterAPIKeysApi(configuration);

let keyId: number; //AI Router API key ID (default to undefined)
let aIRouterV1KeyUpdateRequest: AIRouterV1KeyUpdateRequest; //

const { status, data } = await apiInstance.setAIRouterAPIKeyLimitsV1(
    keyId,
    aIRouterV1KeyUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **aIRouterV1KeyUpdateRequest** | **AIRouterV1KeyUpdateRequest**|  | |
| **keyId** | [**number**] | AI Router API key ID | defaults to undefined|


### Return type

**AIRouterV1KeyKeyResource**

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

