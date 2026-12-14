# EcommerceIntegrationsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**disconnectPrintfulV1**](#disconnectprintfulv1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/integrations/printful/connection | Disconnect Printful|
|[**getPrintfulConnectionV1**](#getprintfulconnectionv1) | **GET** /api/ecommerce/v1/stores/{store_id}/integrations/printful/connection | Get Printful connection|
|[**listPrintfulProductSuggestionsV1**](#listprintfulproductsuggestionsv1) | **GET** /api/ecommerce/v1/stores/{store_id}/integrations/printful/product-suggestions | List Printful product suggestions|
|[**syncProductsFromPrintfulV1**](#syncproductsfromprintfulv1) | **POST** /api/ecommerce/v1/stores/{store_id}/integrations/printful/sync | Sync products from Printful|

# **disconnectPrintfulV1**
> EcommerceV1PrintfulPrintfulDisconnectResource disconnectPrintfulV1()

Disconnect Printful from the store and permanently delete the store\'s Printful products, so shoppers can no longer buy them. Orders already placed are kept. Reconnecting in the store admin and syncing brings back only the products that still exist in Printful. Succeeds with `connected: false` also when the store was not connected. 403: delegated access cannot disconnect Printful.

### Example

```typescript
import {
    EcommerceIntegrationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceIntegrationsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.disconnectPrintfulV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1PrintfulPrintfulDisconnectResource**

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
|**403** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPrintfulConnectionV1**
> EcommerceV1PrintfulPrintfulConnectionResource getPrintfulConnectionV1()

Report whether the store is connected to Printful (print on demand) and the product sync status of each connection. Printful cannot be connected through the API: when `connected` is false, or a connection has `requires_reauth` true, send the owner `admin_url` to connect or reconnect it in the store admin, then call this again to confirm. Call it after starting a Printful product sync to see when the sync finished.

### Example

```typescript
import {
    EcommerceIntegrationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceIntegrationsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.getPrintfulConnectionV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1PrintfulPrintfulConnectionResource**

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

# **listPrintfulProductSuggestionsV1**
> EcommerceV1PrintfulPrintfulProductSuggestionListResource listPrintfulProductSuggestionsV1()

List up to three of Printful\'s bestselling catalog products, one per category, with their image, colors and sizes. The list is empty when the store has not connected Printful or Printful cannot be reached. Products cannot be designed or added through the API: the owner designs them in Printful, then a Printful product sync brings them into the store.

### Example

```typescript
import {
    EcommerceIntegrationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceIntegrationsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.listPrintfulProductSuggestionsV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1PrintfulPrintfulProductSuggestionListResource**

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

# **syncProductsFromPrintfulV1**
> EcommerceV1PrintfulPrintfulSyncResource syncProductsFromPrintfulV1()

Start a background sync of the products Printful still lists for the store. New products are added as active until the store reaches its plan\'s product limit (the rest are skipped), and are skipped altogether when the plan does not allow print-on-demand products. Changed products are updated, and variants removed from a listed product are deleted (the product too once no variants are left). It returns at once; get the Printful connection to see when it finished. 400 `printful_not_connected`: Printful is not connected. 400 `printful_reauth_required`: Printful rejected the connection; send the owner `admin_url` from the Printful connection to reconnect it. 409 `printful_sync_in_progress`: a sync is already running. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceIntegrationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceIntegrationsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.syncProductsFromPrintfulV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1PrintfulPrintfulSyncResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**400** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

