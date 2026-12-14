# EcommerceOrdersApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**cancelAnOrderV1**](#cancelanorderv1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/cancel | Cancel an order|
|[**createOrderDownloadsLinkV1**](#createorderdownloadslinkv1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/downloads-link | Create order downloads link|
|[**emailInvoiceArchiveV1**](#emailinvoicearchivev1) | **POST** /api/ecommerce/v1/stores/{store_id}/invoices/exports | Email invoice archive|
|[**fulfilAnOrderV1**](#fulfilanorderv1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/fulfill | Fulfil an order|
|[**listOrderInvoicesV1**](#listorderinvoicesv1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/invoices | List order invoices|
|[**listStoreOrdersV1**](#liststoreordersv1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders | List store orders|
|[**markAnOrderAsRefundedV1**](#markanorderasrefundedv1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/mark-refunded | Mark an order as refunded|
|[**resendOrderDigitalProductsEmailV1**](#resendorderdigitalproductsemailv1) | **POST** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/digital-email/resend | Resend order digital products email|
|[**retrieveAnOrderV1**](#retrieveanorderv1) | **GET** /api/ecommerce/v1/stores/{store_id}/orders/{order_id} | Retrieve an order|
|[**updateOrderTrackingV1**](#updateordertrackingv1) | **PUT** /api/ecommerce/v1/stores/{store_id}/orders/{order_id}/tracking | Update order tracking|

# **cancelAnOrderV1**
> EcommerceV1OrderOrderResponseResource cancelAnOrderV1(ecommerceV1OrderCancelRequest)

Cancel the order and optionally email the customer. Returns the updated order summary.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration,
    EcommerceV1OrderCancelRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //The ID of the store that owns the order. (default to undefined)
let orderId: string; //The ID of the order to cancel. (default to undefined)
let ecommerceV1OrderCancelRequest: EcommerceV1OrderCancelRequest; //

const { status, data } = await apiInstance.cancelAnOrderV1(
    storeId,
    orderId,
    ecommerceV1OrderCancelRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1OrderCancelRequest** | **EcommerceV1OrderCancelRequest**|  | |
| **storeId** | [**string**] | The ID of the store that owns the order. | defaults to undefined|
| **orderId** | [**string**] | The ID of the order to cancel. | defaults to undefined|


### Return type

**EcommerceV1OrderOrderResponseResource**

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

# **createOrderDownloadsLinkV1**
> EcommerceV1OrderOrderDownloadsLinkResponseResource createOrderDownloadsLinkV1()

Return a link to the buyer\'s download page for one order with digital products, to see what the buyer sees or to paste into a reply to them. Sends nothing. The page shows the order\'s real state: its files when paid, otherwise that it is not paid, refunded or canceled. Each file\'s download period counts from when this link is created. The link works for one year and anyone with it can download the files. 409 order_digital_items_missing: the order has no digital products. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let orderId: string; //Order ID from the orders list. (default to undefined)

const { status, data } = await apiInstance.createOrderDownloadsLinkV1(
    storeId,
    orderId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **orderId** | [**string**] | Order ID from the orders list. | defaults to undefined|


### Return type

**EcommerceV1OrderOrderDownloadsLinkResponseResource**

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
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **emailInvoiceArchiveV1**
> EcommerceV1InvoiceInvoiceExportResource emailInvoiceArchiveV1(ecommerceV1InvoiceExportRequest)

Email the store owner a link to a ZIP of the invoices the store issued from `from` to `to` (inclusive days): the stored PDFs, cancellation documents included, and a CSV register with each invoice\'s buyer and net, tax and gross per tax rate. Returns at once; the emailed link works for 48 hours. It does not return the archive or the link and emails no one but the owner. A range spans at most 366 days and 10000 invoices. 400 codes: invoice_archive_range_too_long, invoice_archive_no_documents, invoice_archive_too_many_documents. 409 invoice_archive_no_owner_email. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration,
    EcommerceV1InvoiceExportRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1InvoiceExportRequest: EcommerceV1InvoiceExportRequest; //

const { status, data } = await apiInstance.emailInvoiceArchiveV1(
    storeId,
    ecommerceV1InvoiceExportRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1InvoiceExportRequest** | **EcommerceV1InvoiceExportRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1InvoiceInvoiceExportResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**400** | Error response |  -  |
|**401** | Unauthenticated response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **fulfilAnOrderV1**
> EcommerceV1OrderOrderResponseResource fulfilAnOrderV1(ecommerceV1OrderFulfillRequest)

Create a fulfilment for the order and attach tracking in one call. Omit items to fulfil every remaining unfulfilled item. Returns the updated order summary.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration,
    EcommerceV1OrderFulfillRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //The ID of the store that owns the order. (default to undefined)
let orderId: string; //The ID of the order to fulfil. (default to undefined)
let ecommerceV1OrderFulfillRequest: EcommerceV1OrderFulfillRequest; //

const { status, data } = await apiInstance.fulfilAnOrderV1(
    storeId,
    orderId,
    ecommerceV1OrderFulfillRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1OrderFulfillRequest** | **EcommerceV1OrderFulfillRequest**|  | |
| **storeId** | [**string**] | The ID of the store that owns the order. | defaults to undefined|
| **orderId** | [**string**] | The ID of the order to fulfil. | defaults to undefined|


### Return type

**EcommerceV1OrderOrderResponseResource**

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

# **listOrderInvoicesV1**
> EcommerceV1OrderOrderInvoiceListResource listOrderInvoicesV1()

List the invoices issued for an order, oldest first, with each one\'s number, type, issue date and cancellation date. An empty list means the order has no invoice yet. Returns no PDF and issues, cancels or sends nothing.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let orderId: string; //Order ID from the orders list. (default to undefined)

const { status, data } = await apiInstance.listOrderInvoicesV1(
    storeId,
    orderId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **orderId** | [**string**] | Order ID from the orders list. | defaults to undefined|


### Return type

**EcommerceV1OrderOrderInvoiceListResource**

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

# **listStoreOrdersV1**
> EcommerceListStoreOrdersV1200Response listStoreOrdersV1()

List a store\'s orders newest first as summaries. Filter by status, payment or fulfilment status, customer email, order number or a free-text query. Amounts are in the smallest currency unit. Retrieve a single order for its line items, addresses and fulfilments.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //The ID of the store to list orders for. (default to undefined)
let status: Array<'pending' | 'completed' | 'archived' | 'canceled' | 'requires_action'>; //Order statuses to include. (optional) (default to undefined)
let paymentStatus: Array<'not_paid' | 'awaiting' | 'captured' | 'partially_refunded' | 'refunded' | 'canceled' | 'requires_action' | 'not_required'>; //Payment statuses to include. A paid order is \"captured\". (optional) (default to undefined)
let fulfillmentStatus: Array<'not_fulfilled' | 'partially_fulfilled' | 'fulfilled' | 'partially_shipped' | 'shipped' | 'partially_returned' | 'returned' | 'canceled' | 'requires_action'>; //Fulfilment statuses to include. (optional) (default to undefined)
let email: string; //Customer email, matched exactly. (optional) (default to undefined)
let displayId: string; //The order number the merchant and customer see. (optional) (default to undefined)
let q: string; //Free-text search over customer name, email, order number and line items. (optional) (default to undefined)
let createdAtFrom: string; //Earliest creation time to include, inclusive. Accepts a date or ISO date-time (UTC). (optional) (default to undefined)
let createdAtTo: string; //Latest creation time to include, inclusive. A bare date covers that whole day. (optional) (default to undefined)
let page: number; //Page number (optional) (default to undefined)

const { status, data } = await apiInstance.listStoreOrdersV1(
    storeId,
    status,
    paymentStatus,
    fulfillmentStatus,
    email,
    displayId,
    q,
    createdAtFrom,
    createdAtTo,
    page
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store to list orders for. | defaults to undefined|
| **status** | **Array<&#39;pending&#39; &#124; &#39;completed&#39; &#124; &#39;archived&#39; &#124; &#39;canceled&#39; &#124; &#39;requires_action&#39;>** | Order statuses to include. | (optional) defaults to undefined|
| **paymentStatus** | **Array<&#39;not_paid&#39; &#124; &#39;awaiting&#39; &#124; &#39;captured&#39; &#124; &#39;partially_refunded&#39; &#124; &#39;refunded&#39; &#124; &#39;canceled&#39; &#124; &#39;requires_action&#39; &#124; &#39;not_required&#39;>** | Payment statuses to include. A paid order is \&quot;captured\&quot;. | (optional) defaults to undefined|
| **fulfillmentStatus** | **Array<&#39;not_fulfilled&#39; &#124; &#39;partially_fulfilled&#39; &#124; &#39;fulfilled&#39; &#124; &#39;partially_shipped&#39; &#124; &#39;shipped&#39; &#124; &#39;partially_returned&#39; &#124; &#39;returned&#39; &#124; &#39;canceled&#39; &#124; &#39;requires_action&#39;>** | Fulfilment statuses to include. | (optional) defaults to undefined|
| **email** | [**string**] | Customer email, matched exactly. | (optional) defaults to undefined|
| **displayId** | [**string**] | The order number the merchant and customer see. | (optional) defaults to undefined|
| **q** | [**string**] | Free-text search over customer name, email, order number and line items. | (optional) defaults to undefined|
| **createdAtFrom** | [**string**] | Earliest creation time to include, inclusive. Accepts a date or ISO date-time (UTC). | (optional) defaults to undefined|
| **createdAtTo** | [**string**] | Latest creation time to include, inclusive. A bare date covers that whole day. | (optional) defaults to undefined|
| **page** | [**number**] | Page number | (optional) defaults to undefined|


### Return type

**EcommerceListStoreOrdersV1200Response**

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

# **markAnOrderAsRefundedV1**
> EcommerceV1OrderOrderResponseResource markAnOrderAsRefundedV1(ecommerceV1OrderMarkRefundedRequest)

Record a refund the store owner already made outside the store. No money moves and no email is sent. Only open manual-payment orders flagged with `metadata.manual_refund_required` and not already refunded are eligible (otherwise 409). Omitting `amount` refunds the remaining balance, or marks the order refunded if the balance is zero; on a mixed order with cancelled appointments and active lines, an appointment-cancellation flag refunds the cancelled totals less prior refunds, and any other flag leaves the order unchanged. A full refund restores stock, discounts and gift card usage. An amount above the refundable balance returns 400. Returns the order summary. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration,
    EcommerceV1OrderMarkRefundedRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let orderId: string; //Order ID from the orders list. (default to undefined)
let ecommerceV1OrderMarkRefundedRequest: EcommerceV1OrderMarkRefundedRequest; //

const { status, data } = await apiInstance.markAnOrderAsRefundedV1(
    storeId,
    orderId,
    ecommerceV1OrderMarkRefundedRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1OrderMarkRefundedRequest** | **EcommerceV1OrderMarkRefundedRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **orderId** | [**string**] | Order ID from the orders list. | defaults to undefined|


### Return type

**EcommerceV1OrderOrderResponseResource**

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

# **resendOrderDigitalProductsEmailV1**
> EcommerceV1OrderOrderDigitalEmailResponseResource resendOrderDigitalProductsEmailV1()

Email the customer of one paid order the download links of its digital products again, with fresh links, to the address on the order and in the language they checked out in. Sends only the digital products email, never the order confirmation, and cannot send to another address. An email cannot be unsent. 409 codes: order_email_missing, order_digital_items_missing, order_not_paid (unpaid, refunded or canceled). 429 order_digital_email_resend_rate_limited: at most 5 resends per order in 10 minutes; wait instead of retrying. Returns the address the email was sent to. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let orderId: string; //Order ID from the orders list. (default to undefined)

const { status, data } = await apiInstance.resendOrderDigitalProductsEmailV1(
    storeId,
    orderId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **orderId** | [**string**] | Order ID from the orders list. | defaults to undefined|


### Return type

**EcommerceV1OrderOrderDigitalEmailResponseResource**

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
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**429** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **retrieveAnOrderV1**
> EcommerceV1OrderOrderDetailResponseResource retrieveAnOrderV1()

Retrieve one order in full: line items (each with the id the fulfil endpoint needs), addresses, the totals breakdown and fulfilments with tracking. Amounts are in the smallest currency unit.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //The ID of the store that owns the order. (default to undefined)
let orderId: string; //The ID of the order to retrieve. (default to undefined)

const { status, data } = await apiInstance.retrieveAnOrderV1(
    storeId,
    orderId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store that owns the order. | defaults to undefined|
| **orderId** | [**string**] | The ID of the order to retrieve. | defaults to undefined|


### Return type

**EcommerceV1OrderOrderDetailResponseResource**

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

# **updateOrderTrackingV1**
> EcommerceV1OrderOrderDetailResponseResource updateOrderTrackingV1(ecommerceV1OrderUpdateTrackingRequest)

Replace the tracking numbers and URLs of one fulfilment of an order. Use it to add or correct tracking after fulfilment instead of cancelling and fulfilling again, which emails the customer a second shipping confirmation. `tracking` is the complete list: numbers left out are removed. The customer is emailed the new tracking unless `notify_customer` is false. Omit `fulfillment_id` unless the order has several fulfilments that are not canceled (otherwise 409); take the ID from the order detail `fulfillments`. Tracking that TikTok Shop, Shiprocket, Printful or a bought shipping label supplies cannot be edited (409). Returns the updated order detail. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceOrdersApi,
    Configuration,
    EcommerceV1OrderUpdateTrackingRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceOrdersApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let orderId: string; //Order ID from the orders list. (default to undefined)
let ecommerceV1OrderUpdateTrackingRequest: EcommerceV1OrderUpdateTrackingRequest; //

const { status, data } = await apiInstance.updateOrderTrackingV1(
    storeId,
    orderId,
    ecommerceV1OrderUpdateTrackingRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1OrderUpdateTrackingRequest** | **EcommerceV1OrderUpdateTrackingRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **orderId** | [**string**] | Order ID from the orders list. | defaults to undefined|


### Return type

**EcommerceV1OrderOrderDetailResponseResource**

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
|**404** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

