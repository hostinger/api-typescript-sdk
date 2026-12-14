# EcommerceTaxesApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createATaxRegionV1**](#createataxregionv1) | **POST** /api/ecommerce/v1/stores/{store_id}/tax-regions | Create a tax region|
|[**deleteATaxRegionV1**](#deleteataxregionv1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id} | Delete a tax region|
|[**listTaxRegionCountriesV1**](#listtaxregioncountriesv1) | **GET** /api/ecommerce/v1/stores/{store_id}/tax-regions/countries | List tax region countries|
|[**listTaxRegionsV1**](#listtaxregionsv1) | **GET** /api/ecommerce/v1/stores/{store_id}/tax-regions | List tax regions|
|[**setATaxRegionRateV1**](#setataxregionratev1) | **PUT** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id}/tax-rate | Set a tax region rate|
|[**updateATaxRegionV1**](#updateataxregionv1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/tax-regions/{tax_region_id} | Update a tax region|

# **createATaxRegionV1**
> EcommerceV1TaxTaxRegionCreationResource createATaxRegionV1(ecommerceV1TaxStoreRequest)

Create a tax region for countries no other region of the store covers, with codes from the tax region countries list. The region charges no tax until its rate is set. 400: a country not allowed in tax regions (tax_region_country_not_allowed), or a country or province already in another region. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceTaxesApi,
    Configuration,
    EcommerceV1TaxStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceTaxesApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1TaxStoreRequest: EcommerceV1TaxStoreRequest; //

const { status, data } = await apiInstance.createATaxRegionV1(
    storeId,
    ecommerceV1TaxStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1TaxStoreRequest** | **EcommerceV1TaxStoreRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1TaxTaxRegionCreationResource**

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
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteATaxRegionV1**
> CommonSuccessEmptyResource deleteATaxRegionV1()

Delete a tax region and its rate; it cannot be restored. Open checkouts from its countries stop being taxed until another region covers them. Placed orders keep their tax.

### Example

```typescript
import {
    EcommerceTaxesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceTaxesApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let taxRegionId: string; //Tax region ID from the tax regions list. (default to undefined)

const { status, data } = await apiInstance.deleteATaxRegionV1(
    storeId,
    taxRegionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **taxRegionId** | [**string**] | Tax region ID from the tax regions list. | defaults to undefined|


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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listTaxRegionCountriesV1**
> EcommerceV1TaxTaxRegionCountryListResource listTaxRegionCountriesV1()

List the countries a tax region can contain, each with the province codes to send for it. For a country with a non-empty `provinces` list send the province codes the region covers; otherwise send `provinces: []`. The list does not exclude countries another region already covers.

### Example

```typescript
import {
    EcommerceTaxesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceTaxesApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.listTaxRegionCountriesV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1TaxTaxRegionCountryListResource**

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

# **listTaxRegionsV1**
> EcommerceV1TaxTaxRegionListResource listTaxRegionsV1()

List all of the store\'s tax regions. A tax region is a named group of countries, or of provinces such as `us-ca`, that share one tax rate; a shopper is taxed by the region covering their billing country, and shoppers outside every region pay no tax. Each region returns its countries and `tax_rates` (empty when no rate is set). A country or province belongs to at most one region.

### Example

```typescript
import {
    EcommerceTaxesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceTaxesApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.listTaxRegionsV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1TaxTaxRegionListResource**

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

# **setATaxRegionRateV1**
> EcommerceV1TaxTaxRegionResponseResource setATaxRegionRateV1(ecommerceV1TaxSetRateRequest)

Set the rate shoppers from a tax region pay. A region has one rate: this creates it when the region has none and otherwise replaces its code and rate. Open checkouts pick up the new rate when their items, address, discounts or shipping change; placed orders keep their tax. To stop charging tax in a region, delete it. 409 tax_region_has_multiple_tax_rates: the region already has more than one rate; delete and recreate it. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceTaxesApi,
    Configuration,
    EcommerceV1TaxSetRateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceTaxesApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let taxRegionId: string; //Tax region ID from the tax regions list. (default to undefined)
let ecommerceV1TaxSetRateRequest: EcommerceV1TaxSetRateRequest; //

const { status, data } = await apiInstance.setATaxRegionRateV1(
    storeId,
    taxRegionId,
    ecommerceV1TaxSetRateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1TaxSetRateRequest** | **EcommerceV1TaxSetRateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **taxRegionId** | [**string**] | Tax region ID from the tax regions list. | defaults to undefined|


### Return type

**EcommerceV1TaxTaxRegionResponseResource**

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

# **updateATaxRegionV1**
> EcommerceV1TaxTaxRegionResponseResource updateATaxRegionV1(ecommerceV1TaxUpdateRequest)

Rename a tax region and replace its countries. `countries` replaces the saved list: a country or province left out is removed from the region and its shoppers stop paying tax until another region covers it. Read the region first and send its full list with the change applied. The region\'s tax rate is kept. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceTaxesApi,
    Configuration,
    EcommerceV1TaxUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceTaxesApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let taxRegionId: string; //Tax region ID from the tax regions list. (default to undefined)
let ecommerceV1TaxUpdateRequest: EcommerceV1TaxUpdateRequest; //

const { status, data } = await apiInstance.updateATaxRegionV1(
    storeId,
    taxRegionId,
    ecommerceV1TaxUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1TaxUpdateRequest** | **EcommerceV1TaxUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **taxRegionId** | [**string**] | Tax region ID from the tax regions list. | defaults to undefined|


### Return type

**EcommerceV1TaxTaxRegionResponseResource**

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
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

