# EcommerceStoresApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createStoreV1**](#createstorev1) | **POST** /api/ecommerce/v1/stores | Create store|
|[**deleteStoreV1**](#deletestorev1) | **DELETE** /api/ecommerce/v1/stores/{store_id} | Delete store|
|[**getQuickLinkSocialProfilesV1**](#getquicklinksocialprofilesv1) | **GET** /api/ecommerce/v1/stores/{store_id}/quick-link/social-profiles | Get Quick Link social profiles|
|[**getStoreMetadataV1**](#getstoremetadatav1) | **GET** /api/ecommerce/v1/stores/{store_id}/metadata | Get store metadata|
|[**getStoresV1**](#getstoresv1) | **GET** /api/ecommerce/v1/stores | Get stores|
|[**setStoreTaxModelV1**](#setstoretaxmodelv1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/tax-model | Set store tax model|
|[**updateQuickLinkSocialProfilesV1**](#updatequicklinksocialprofilesv1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/quick-link/social-profiles | Update Quick Link social profiles|
|[**updateStoreSettingsV1**](#updatestoresettingsv1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/details | Update store settings|
|[**updateStoreV1**](#updatestorev1) | **PATCH** /api/ecommerce/v1/stores/{store_id} | Update store|

# **createStoreV1**
> EcommerceV1StoreStoreCreationResource createStoreV1(ecommerceV1StoreStoreRequest)

Create a new store for your account.  A primary sales channel is created alongside the store.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration,
    EcommerceV1StoreStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let ecommerceV1StoreStoreRequest: EcommerceV1StoreStoreRequest; //

const { status, data } = await apiInstance.createStoreV1(
    ecommerceV1StoreStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1StoreStoreRequest** | **EcommerceV1StoreStoreRequest**|  | |


### Return type

**EcommerceV1StoreStoreCreationResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteStoreV1**
> EcommerceV1StoreStoreDeleteResource deleteStoreV1()

Soft-delete a store owned by your account.  The underlying store data is preserved; only the store is marked as deleted.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let storeId: string; //The ID of the store to delete. (default to undefined)

const { status, data } = await apiInstance.deleteStoreV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store to delete. | defaults to undefined|


### Return type

**EcommerceV1StoreStoreDeleteResource**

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

# **getQuickLinkSocialProfilesV1**
> EcommerceV1StoreSocialProfilesResource getQuickLinkSocialProfilesV1()

Get the public Facebook, Instagram and TikTok profile URLs shown on the store\'s Quick Link page. `social_profiles` is null when the store has no Quick Link.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.getQuickLinkSocialProfilesV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1StoreSocialProfilesResource**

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

# **getStoreMetadataV1**
> EcommerceV1StoreStoreMetadataResource getStoreMetadataV1()

Get a store\'s readiness metadata: whether payment methods and shipping are configured, plus its default currency. Useful to verify prerequisites before building a storefront.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let storeId: string; //The ID of the store to read metadata for. (default to undefined)

const { status, data } = await apiInstance.getStoreMetadataV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store to read metadata for. | defaults to undefined|


### Return type

**EcommerceV1StoreStoreMetadataResource**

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

# **getStoresV1**
> EcommerceGetStoresV1200Response getStoresV1()

Retrieve the stores associated with your account.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let page: number; //Page number (optional) (default to undefined)

const { status, data } = await apiInstance.getStoresV1(
    page
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] | Page number | (optional) defaults to undefined|


### Return type

**EcommerceGetStoresV1200Response**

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

# **setStoreTaxModelV1**
> EcommerceV1StoreStoreDetailsResource setStoreTaxModelV1(ecommerceV1StoreTaxModelUpdateRequest)

Set how the store collects tax: `included_in_product_price` (the shopper pays the product price and the tax is part of it) or `calculated_on_top` (tax is added as a separate line at checkout). It applies to the rates of the store\'s tax regions; shoppers outside every region pay no tax either way. Open checkouts pick up the change when their items, address, discounts or shipping change; placed orders keep their totals. Returns the store details after the change. 403: delegated access cannot change the tax model.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration,
    EcommerceV1StoreTaxModelUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1StoreTaxModelUpdateRequest: EcommerceV1StoreTaxModelUpdateRequest; //

const { status, data } = await apiInstance.setStoreTaxModelV1(
    storeId,
    ecommerceV1StoreTaxModelUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1StoreTaxModelUpdateRequest** | **EcommerceV1StoreTaxModelUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1StoreStoreDetailsResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**401** | Unauthenticated response |  -  |
|**403** | Error response |  -  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateQuickLinkSocialProfilesV1**
> EcommerceV1StoreSocialProfilesResource updateQuickLinkSocialProfilesV1(ecommerceV1StoreSocialProfileUpdateRequest)

Add, change or clear the Facebook, Instagram and TikTok links on the store\'s Quick Link page. Send a full HTTP or HTTPS profile URL, or null to remove a link; omitted networks keep their links. Returns all three saved values. 403: the store has no Quick Link, or delegated access cannot change store details.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration,
    EcommerceV1StoreSocialProfileUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1StoreSocialProfileUpdateRequest: EcommerceV1StoreSocialProfileUpdateRequest; //

const { status, data } = await apiInstance.updateQuickLinkSocialProfilesV1(
    storeId,
    ecommerceV1StoreSocialProfileUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1StoreSocialProfileUpdateRequest** | **EcommerceV1StoreSocialProfileUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1StoreSocialProfilesResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**401** | Unauthenticated response |  -  |
|**403** | Error response |  -  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateStoreSettingsV1**
> EcommerceV1StoreStoreDetailsResource updateStoreSettingsV1(ecommerceV1StoreDetailsUpdateRequest)

Change the store\'s legal company name, contact email, language, business address, invoice logo or measurement system. Send at least one field; omitted fields keep their values. In `company_address` only the sent fields change, and null clears one. The store name (rename the store instead) and the store country cannot be changed here. The contact email receives order notifications and is shown to shoppers. Returns the store details after the change. 400: the logo is not an image on the store CDN, the email is refused, or the store has no contact email yet and none was sent. 403: delegated access cannot change store details. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration,
    EcommerceV1StoreDetailsUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1StoreDetailsUpdateRequest: EcommerceV1StoreDetailsUpdateRequest; //

const { status, data } = await apiInstance.updateStoreSettingsV1(
    storeId,
    ecommerceV1StoreDetailsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1StoreDetailsUpdateRequest** | **EcommerceV1StoreDetailsUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1StoreStoreDetailsResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**400** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**403** | Error response |  -  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateStoreV1**
> EcommerceV1StoreStoreUpdateResource updateStoreV1(ecommerceV1StoreUpdateRequest)

Update a store. Only the name can be changed for now: it is trimmed and must be 1-255 characters; no other store field changes. To change the legal company name or contact details, update the store details instead. Plans are managed in hPanel only.

### Example

```typescript
import {
    EcommerceStoresApi,
    Configuration,
    EcommerceV1StoreUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceStoresApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1StoreUpdateRequest: EcommerceV1StoreUpdateRequest; //

const { status, data } = await apiInstance.updateStoreV1(
    storeId,
    ecommerceV1StoreUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1StoreUpdateRequest** | **EcommerceV1StoreUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1StoreStoreUpdateResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

