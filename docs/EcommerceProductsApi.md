# EcommerceProductsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**changeProductTypeV1**](#changeproducttypev1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/change-type | Change product type|
|[**createAProductImageUploadURLV1**](#createaproductimageuploadurlv1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/{product_id}/images/upload-url | Create a product image upload URL|
|[**createDigitalProductV1**](#createdigitalproductv1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/digital | Create digital product|
|[**createPhysicalProductV1**](#createphysicalproductv1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/physical | Create physical product|
|[**createProductExportLinkV1**](#createproductexportlinkv1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/export-url | Create product export link|
|[**deleteAProductV1**](#deleteaproductv1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/products/{product_id} | Delete a product|
|[**listProductsV1**](#listproductsv1) | **GET** /api/ecommerce/v1/stores/{store_id}/products | List products|
|[**previewProductTypeChangeV1**](#previewproducttypechangev1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/change-type/preview | Preview product type change|
|[**sortAllProductsV1**](#sortallproductsv1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/orders/batch | Sort all products|
|[**updateAProductV1**](#updateaproductv1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/products/{product_id} | Update a product|
|[**uploadAndAttachAProductImageV1**](#uploadandattachaproductimagev1) | **POST** /api/ecommerce/v1/stores/{store_id}/products/{product_id}/images | Upload and attach a product image|

# **changeProductTypeV1**
> EcommerceV1ProductProductTypeChangeResource changeProductTypeV1(ecommerceV1ProductChangeProductTypeRequest)

Change existing products between physical, service and digital, keeping their ID, name, description, media, prices and links. Changes all listed products or none: if any is blocked (more than one variant to digital, a free price to physical or service) nothing changes and 400 product_type_change_blocked is returned; preview the change first to see the reasons per product. Products leave sales channels that do not sell the new type, and a product turning digital without a file becomes Inactive. Booking, subscription, print on demand, gift card and donation products are not supported. 402 product_type_not_allowed: the store\'s plan does not allow the type. 409 product_type_change_conflict: a product changed type at the same time; retry. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration,
    EcommerceV1ProductChangeProductTypeRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1ProductChangeProductTypeRequest: EcommerceV1ProductChangeProductTypeRequest; //

const { status, data } = await apiInstance.changeProductTypeV1(
    storeId,
    ecommerceV1ProductChangeProductTypeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ProductChangeProductTypeRequest** | **EcommerceV1ProductChangeProductTypeRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1ProductProductTypeChangeResource**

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
|**402** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**403** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createAProductImageUploadURLV1**
> EcommerceV1ProductProductImageUploadUrlResource createAProductImageUploadURLV1()

Returns a signed URL to upload a product image to (multipart/form-data POST). Then call the attach-image endpoint with the returned object_name to scan and attach it to the product.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //The ID of the store the product belongs to. (default to undefined)
let productId: string; //The ID of the product the image will be attached to. (default to undefined)

const { status, data } = await apiInstance.createAProductImageUploadURLV1(
    storeId,
    productId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store the product belongs to. | defaults to undefined|
| **productId** | [**string**] | The ID of the product the image will be attached to. | defaults to undefined|


### Return type

**EcommerceV1ProductProductImageUploadUrlResource**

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

# **createDigitalProductV1**
> EcommerceV1ProductProductCreationResource createDigitalProductV1(ecommerceV1ProductCreateDigitalProductRequest)

Create a published digital product with a single variant and an optional external download link.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration,
    EcommerceV1ProductCreateDigitalProductRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //The ID of the store to create the product in. (default to undefined)
let ecommerceV1ProductCreateDigitalProductRequest: EcommerceV1ProductCreateDigitalProductRequest; //

const { status, data } = await apiInstance.createDigitalProductV1(
    storeId,
    ecommerceV1ProductCreateDigitalProductRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ProductCreateDigitalProductRequest** | **EcommerceV1ProductCreateDigitalProductRequest**|  | |
| **storeId** | [**string**] | The ID of the store to create the product in. | defaults to undefined|


### Return type

**EcommerceV1ProductProductCreationResource**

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

# **createPhysicalProductV1**
> EcommerceV1ProductProductCreationResource createPhysicalProductV1(ecommerceV1ProductCreatePhysicalProductRequest)

Create a published physical product with a single variant priced in the store currency.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration,
    EcommerceV1ProductCreatePhysicalProductRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //The ID of the store to create the product in. (default to undefined)
let ecommerceV1ProductCreatePhysicalProductRequest: EcommerceV1ProductCreatePhysicalProductRequest; //

const { status, data } = await apiInstance.createPhysicalProductV1(
    storeId,
    ecommerceV1ProductCreatePhysicalProductRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ProductCreatePhysicalProductRequest** | **EcommerceV1ProductCreatePhysicalProductRequest**|  | |
| **storeId** | [**string**] | The ID of the store to create the product in. | defaults to undefined|


### Return type

**EcommerceV1ProductProductCreationResource**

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

# **createProductExportLinkV1**
> EcommerceV1ProductProductExportUrlResource createProductExportLinkV1()

Create a download link for a CSV of every product in the store, in any status or type, with one row per variant, for a backup, a spreadsheet copy or moving the catalogue elsewhere. The export always covers the whole store and cannot be filtered; editing the file changes nothing in the store. The link works for 15 minutes and at most 3 downloads. 429 product_export_cooldown: an export link was created moments ago or an export is downloading; try again later instead of retrying in a loop. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.createProductExportLinkV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1ProductProductExportUrlResource**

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
|**429** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteAProductV1**
> EcommerceV1ProductProductDeletedResource deleteAProductV1()

Delete a product and its variants from the store. A subscription product with active subscribers is archived instead of deleted so its data stays available.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //The ID of the store that owns the product. (default to undefined)
let productId: string; //The ID of the product to delete. (default to undefined)

const { status, data } = await apiInstance.deleteAProductV1(
    storeId,
    productId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store that owns the product. | defaults to undefined|
| **productId** | [**string**] | The ID of the product to delete. | defaults to undefined|


### Return type

**EcommerceV1ProductProductDeletedResource**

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

# **listProductsV1**
> EcommerceListProductsV1200Response listProductsV1()

List a store\'s products newest first as lean summaries (name, status, thumbnail, variant count and price range). Prices are integers in the smallest currency unit and live on variants. Filter by status, free text or a set of product ids. Use include=variants to embed each product\'s variants with prices and inventory, and include=media to embed its media.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //The ID of the store to list products for. (default to undefined)
let productIds: Array<string>; //Restrict to these product ids. Doubles as a single-product lookup. Up to 200 ids. (optional) (default to undefined)
let status: Array<'draft' | 'proposed' | 'published' | 'rejected' | 'archived'>; //Product statuses to include. (optional) (default to undefined)
let q: string; //Free-text search over product title and SKU. (optional) (default to undefined)
let include: Array<'variants' | 'media'>; //Opt-in heavy data: \"variants\" embeds each product\'s variants; \"media\" embeds its media. (optional) (default to undefined)
let page: number; //Page number (optional) (default to undefined)

const { status, data } = await apiInstance.listProductsV1(
    storeId,
    productIds,
    status,
    q,
    include,
    page
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store to list products for. | defaults to undefined|
| **productIds** | **Array&lt;string&gt;** | Restrict to these product ids. Doubles as a single-product lookup. Up to 200 ids. | (optional) defaults to undefined|
| **status** | **Array<&#39;draft&#39; &#124; &#39;proposed&#39; &#124; &#39;published&#39; &#124; &#39;rejected&#39; &#124; &#39;archived&#39;>** | Product statuses to include. | (optional) defaults to undefined|
| **q** | [**string**] | Free-text search over product title and SKU. | (optional) defaults to undefined|
| **include** | **Array<&#39;variants&#39; &#124; &#39;media&#39;>** | Opt-in heavy data: \&quot;variants\&quot; embeds each product\&#39;s variants; \&quot;media\&quot; embeds its media. | (optional) defaults to undefined|
| **page** | [**number**] | Page number | (optional) defaults to undefined|


### Return type

**EcommerceListProductsV1200Response**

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

# **previewProductTypeChangeV1**
> EcommerceV1ProductProductTypeChangePreviewResource previewProductTypeChangeV1(ecommerceV1ProductChangeProductTypeRequest)

Show, without changing anything, what changing products between physical, service and digital would do: which are blocked and why, which become Inactive, which sales channels they leave and which data stays stored but unused. Call it before changing the type. Booking, subscription, print on demand, gift card and donation products are not supported. 402 product_type_not_allowed: the store\'s plan does not allow the type. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration,
    EcommerceV1ProductChangeProductTypeRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1ProductChangeProductTypeRequest: EcommerceV1ProductChangeProductTypeRequest; //

const { status, data } = await apiInstance.previewProductTypeChangeV1(
    storeId,
    ecommerceV1ProductChangeProductTypeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ProductChangeProductTypeRequest** | **EcommerceV1ProductChangeProductTypeRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1ProductProductTypeChangePreviewResource**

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
|**402** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **sortAllProductsV1**
> EcommerceV1ProductProductsSortResource sortAllProductsV1(ecommerceV1ProductSortProductsRequest)

Set how the store\'s All products list (the whole catalogue, not one category) is ordered: `sort` picks a sort (title, price, inventory, date added or bestsellers) or `custom` for the hand-arranged order, and `moves` place products right after another one. Choosing a sort keeps the hand-arranged order, so `custom` brings it back. `moves` act on the order currently shown (the sent `sort`, else the store\'s sort, else the hand-arranged order), save the result as the new hand-arranged order and switch the list to `custom`. Returns the sort now in effect.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration,
    EcommerceV1ProductSortProductsRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1ProductSortProductsRequest: EcommerceV1ProductSortProductsRequest; //

const { status, data } = await apiInstance.sortAllProductsV1(
    storeId,
    ecommerceV1ProductSortProductsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ProductSortProductsRequest** | **EcommerceV1ProductSortProductsRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1ProductProductsSortResource**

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
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateAProductV1**
> EcommerceV1ProductProductResponseResource updateAProductV1(ecommerceV1ProductUpdateRequest)

Update a product\'s name, description, status, SEO settings or collections. Set status to published to make it buyable, draft to hide it, or archived to retire it. SEO settings (title, description, slug) left out keep their values. collection_changes adds or removes collections without touching the others. Variants, prices and inventory are managed through the variant endpoints, not here. Returns the updated product summary.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration,
    EcommerceV1ProductUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //The ID of the store that owns the product. (default to undefined)
let productId: string; //The ID of the product to update. (default to undefined)
let ecommerceV1ProductUpdateRequest: EcommerceV1ProductUpdateRequest; //

const { status, data } = await apiInstance.updateAProductV1(
    storeId,
    productId,
    ecommerceV1ProductUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ProductUpdateRequest** | **EcommerceV1ProductUpdateRequest**|  | |
| **storeId** | [**string**] | The ID of the store that owns the product. | defaults to undefined|
| **productId** | [**string**] | The ID of the product to update. | defaults to undefined|


### Return type

**EcommerceV1ProductProductResponseResource**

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

# **uploadAndAttachAProductImageV1**
> EcommerceV1ProductProductImageUploadResource uploadAndAttachAProductImageV1(ecommerceV1ProductUploadProductImageRequest)

Fetch a raster image (JPEG, PNG, GIF or WebP, max 15MB) from a URL and attach it to a product in a single call. Image downloads require HTTPS on port 443 without embedded credentials. At most one redirect is allowed, and its destination must meet the same requirements. Private or reserved network destinations, unsupported URLs and longer redirect chains are rejected. The image is virus-scanned and validated by content, then stored on the CDN. Set is_thumbnail to make it the product\'s primary image.

### Example

```typescript
import {
    EcommerceProductsApi,
    Configuration,
    EcommerceV1ProductUploadProductImageRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceProductsApi(configuration);

let storeId: string; //The ID of the store the product belongs to. (default to undefined)
let productId: string; //The ID of the product to attach the image to. (default to undefined)
let ecommerceV1ProductUploadProductImageRequest: EcommerceV1ProductUploadProductImageRequest; //

const { status, data } = await apiInstance.uploadAndAttachAProductImageV1(
    storeId,
    productId,
    ecommerceV1ProductUploadProductImageRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1ProductUploadProductImageRequest** | **EcommerceV1ProductUploadProductImageRequest**|  | |
| **storeId** | [**string**] | The ID of the store the product belongs to. | defaults to undefined|
| **productId** | [**string**] | The ID of the product to attach the image to. | defaults to undefined|


### Return type

**EcommerceV1ProductProductImageUploadResource**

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
|**502** | Error response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

