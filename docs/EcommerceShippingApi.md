# EcommerceShippingApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createAShippingRateV1**](#createashippingratev1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates | Create a shipping rate|
|[**createAShippingZoneV1**](#createashippingzonev1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping/zones | Create a shipping zone|
|[**deleteAShippingRateV1**](#deleteashippingratev1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates/{rate_id} | Delete a shipping rate|
|[**deleteAShippingZoneV1**](#deleteashippingzonev1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id} | Delete a shipping zone|
|[**listShippingProvidersV1**](#listshippingprovidersv1) | **GET** /api/ecommerce/v1/stores/{store_id}/shipping/providers | List shipping providers|
|[**listShippingZonesV1**](#listshippingzonesv1) | **GET** /api/ecommerce/v1/stores/{store_id}/shipping/zones | List shipping zones|
|[**setStoreShippingV1**](#setstoreshippingv1) | **POST** /api/ecommerce/v1/stores/{store_id}/shipping | Set store shipping|
|[**updateAShippingRateV1**](#updateashippingratev1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id}/rates/{rate_id} | Update a shipping rate|
|[**updateAShippingZoneV1**](#updateashippingzonev1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/shipping/zones/{zone_id} | Update a shipping zone|

# **createAShippingRateV1**
> EcommerceV1ShippingRateRateCreationResource createAShippingRateV1(ecommerceV1ShippingRateStoreRequest)

Add a flat shipping rate to a shipping zone. Shoppers in the zone\'s countries can pick it at checkout. Amounts are in the smallest unit of the zone currency and weights in grams. Limit the rate to a cart subtotal range or a cart weight range, not both. `preselected: true` makes it the default and clears the default from other rates whose subtotal range overlaps. Carrier rates use a `provider_id` from the shipping providers list; prices calculated by a carrier at checkout are not supported. 400 codes: shipping_rate_provider_unavailable. 404: shipping_zone_not_found. 409: shipping_rate_limit_reached (a zone holds at most 25 rates). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration,
    EcommerceV1ShippingRateStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let zoneId: string; //Shipping zone ID from the shipping zones list. (default to undefined)
let ecommerceV1ShippingRateStoreRequest: EcommerceV1ShippingRateStoreRequest; //

const { status, data } = await apiInstance.createAShippingRateV1(
    storeId,
    zoneId,
    ecommerceV1ShippingRateStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ShippingRateStoreRequest** | **EcommerceV1ShippingRateStoreRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **zoneId** | [**string**] | Shipping zone ID from the shipping zones list. | defaults to undefined|


### Return type

**EcommerceV1ShippingRateRateCreationResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created response |  -  |
|**400** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createAShippingZoneV1**
> EcommerceV1ShippingZoneZoneCreationResource createAShippingZoneV1(ecommerceV1ShippingZoneStoreRequest)

Create a shipping zone for countries or provinces no zone of the store covers yet, with one flat rate at `price` charged in the store\'s default currency. Omit `provinces` to cover the whole country. Other zones are not changed. A country or province can belong to only one zone: one already covered returns 409 shipping_zone_country_taken and nothing is created; list the shipping zones to see which zone covers it. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration,
    EcommerceV1ShippingZoneStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1ShippingZoneStoreRequest: EcommerceV1ShippingZoneStoreRequest; //

const { status, data } = await apiInstance.createAShippingZoneV1(
    storeId,
    ecommerceV1ShippingZoneStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ShippingZoneStoreRequest** | **EcommerceV1ShippingZoneStoreRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1ShippingZoneZoneCreationResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created response |  -  |
|**400** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteAShippingRateV1**
> CommonSuccessEmptyResource deleteAShippingRateV1()

Remove a rate from a shipping zone so shoppers can no longer pick it at checkout; placed orders keep their shipping. The removal is permanent. A zone must keep at least one rate: removing its last rate returns 409 shipping_rate_last, so create the replacement rate first. 409 shipping_rate_provider_managed: the rate belongs to a provider changed only in the store admin. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let zoneId: string; //Shipping zone ID from the shipping zones list. (default to undefined)
let rateId: string; //Shipping rate ID from the zone `rates` in the shipping zones list. (default to undefined)

const { status, data } = await apiInstance.deleteAShippingRateV1(
    storeId,
    zoneId,
    rateId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **zoneId** | [**string**] | Shipping zone ID from the shipping zones list. | defaults to undefined|
| **rateId** | [**string**] | Shipping rate ID from the zone &#x60;rates&#x60; in the shipping zones list. | defaults to undefined|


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
|**200** | Success response |  -  |
|**401** | Unauthenticated response |  -  |
|**403** | Error response |  -  |
|**404** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteAShippingZoneV1**
> CommonSuccessEmptyResource deleteAShippingZoneV1()

Delete a shipping zone together with all of its rates; they cannot be restored. Shoppers in its countries can no longer check out unless another zone covers them. Placed orders keep their shipping. The store\'s last zone cannot be deleted (409 shipping_zone_last). Deleting an already deleted zone succeeds. To stop shipping to only some countries, update the zone instead. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let zoneId: string; //Shipping zone ID from the shipping zones list. (default to undefined)

const { status, data } = await apiInstance.deleteAShippingZoneV1(
    storeId,
    zoneId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **zoneId** | [**string**] | Shipping zone ID from the shipping zones list. | defaults to undefined|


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
|**200** | Success response |  -  |
|**400** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**403** | Error response |  -  |
|**404** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listShippingProvidersV1**
> EcommerceV1ShippingProviderProviderListResource listShippingProvidersV1()

List who can deliver a shipping rate of this store: `manual` (the store\'s own rate) and the carriers available for the store\'s country, e.g. Omniva or LP Express. Pass an `id` as `provider_id` when creating or updating a shipping rate. Connecting a carrier account is done in the store admin.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.listShippingProvidersV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1ShippingProviderProviderListResource**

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

# **listShippingZonesV1**
> EcommerceListShippingZonesV1200Response listShippingZonesV1()

List the store\'s shipping zones, oldest first: the countries each ships to and its rates with price, subtotal and weight conditions and default selection. Use it to see where the store ships and at what cost, and to get zone and rate IDs. A rate with a non-null `managed_by` from a provider the shipping providers list does not return is changed only in the store admin. Amounts are in the smallest currency unit.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let page: number; //Page number (optional) (default to undefined)

const { status, data } = await apiInstance.listShippingZonesV1(
    storeId,
    page
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **page** | [**number**] | Page number | (optional) defaults to undefined|


### Return type

**EcommerceListShippingZonesV1200Response**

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

# **setStoreShippingV1**
> EcommerceV1ShippingShippingResource setStoreShippingV1(ecommerceV1ShippingSetShippingRequest)

Set the flat-rate shipping price for a store, creating the shipping zone if it does not exist yet.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration,
    EcommerceV1ShippingSetShippingRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //The ID of the store to configure shipping for. (default to undefined)
let ecommerceV1ShippingSetShippingRequest: EcommerceV1ShippingSetShippingRequest; //

const { status, data } = await apiInstance.setStoreShippingV1(
    storeId,
    ecommerceV1ShippingSetShippingRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ShippingSetShippingRequest** | **EcommerceV1ShippingSetShippingRequest**|  | |
| **storeId** | [**string**] | The ID of the store to configure shipping for. | defaults to undefined|


### Return type

**EcommerceV1ShippingShippingResource**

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

# **updateAShippingRateV1**
> EcommerceV1ShippingRateRateResponseResource updateAShippingRateV1(ecommerceV1ShippingRateUpdateRequest)

Change a rate of a shipping zone. Omitted fields keep their value. The subtotal and weight conditions are replaced as a whole when any of them is sent: send every condition the rate should keep, because an omitted one is removed and the rate is then offered to more carts. Amounts are in the smallest currency unit, weights in grams. 400 codes: shipping_rate_provider_unavailable, shipping_rate_name_required (moving a carrier rate to `manual` without a name). 404: shipping_zone_not_found, shipping_rate_not_found. 409: shipping_rate_provider_managed (the rate belongs to a provider changed only in the store admin). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration,
    EcommerceV1ShippingRateUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let zoneId: string; //Shipping zone ID from the shipping zones list. (default to undefined)
let rateId: string; //Shipping rate ID from the zone `rates` in the shipping zones list. (default to undefined)
let ecommerceV1ShippingRateUpdateRequest: EcommerceV1ShippingRateUpdateRequest; //

const { status, data } = await apiInstance.updateAShippingRateV1(
    storeId,
    zoneId,
    rateId,
    ecommerceV1ShippingRateUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ShippingRateUpdateRequest** | **EcommerceV1ShippingRateUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **zoneId** | [**string**] | Shipping zone ID from the shipping zones list. | defaults to undefined|
| **rateId** | [**string**] | Shipping rate ID from the zone &#x60;rates&#x60; in the shipping zones list. | defaults to undefined|


### Return type

**EcommerceV1ShippingRateRateResponseResource**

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
|**404** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateAShippingZoneV1**
> EcommerceV1ShippingZoneZoneResponseResource updateAShippingZoneV1(ecommerceV1ShippingZoneUpdateRequest)

Rename a shipping zone, replace its countries, or both; its rates stay unchanged. `countries` replaces the zone\'s whole list: a country or province left out stops shipping through this zone, and shoppers there can no longer check out unless another zone covers it. Send the zone\'s current countries with the change applied. A country or province another zone covers returns 409 shipping_zone_country_taken and nothing changes; remove it from that zone first. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceShippingApi,
    Configuration,
    EcommerceV1ShippingZoneUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceShippingApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let zoneId: string; //Shipping zone ID from the shipping zones list. (default to undefined)
let ecommerceV1ShippingZoneUpdateRequest: EcommerceV1ShippingZoneUpdateRequest; //

const { status, data } = await apiInstance.updateAShippingZoneV1(
    storeId,
    zoneId,
    ecommerceV1ShippingZoneUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ShippingZoneUpdateRequest** | **EcommerceV1ShippingZoneUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **zoneId** | [**string**] | Shipping zone ID from the shipping zones list. | defaults to undefined|


### Return type

**EcommerceV1ShippingZoneZoneResponseResource**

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
|**404** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

