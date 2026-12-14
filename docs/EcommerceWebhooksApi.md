# EcommerceWebhooksApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createAnEcommerceWebhookV1**](#createanecommercewebhookv1) | **POST** /api/ecommerce/v1/stores/{store_id}/webhooks | Create an ecommerce webhook|
|[**deleteAnEcommerceWebhookV1**](#deleteanecommercewebhookv1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id} | Delete an ecommerce webhook|
|[**getAnEcommerceWebhookDeliveryV1**](#getanecommercewebhookdeliveryv1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id}/deliveries/{delivery_id} | Get an ecommerce webhook delivery|
|[**getAnEcommerceWebhookEventPayloadV1**](#getanecommercewebhookeventpayloadv1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/events/{event_id}/payload | Get an ecommerce webhook event payload|
|[**getAnEcommerceWebhookV1**](#getanecommercewebhookv1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id} | Get an ecommerce webhook|
|[**listEcommerceWebhookDeliveriesV1**](#listecommercewebhookdeliveriesv1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id}/deliveries | List ecommerce webhook deliveries|
|[**listEcommerceWebhookSamplesV1**](#listecommercewebhooksamplesv1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks/samples | List ecommerce webhook samples|
|[**listEcommerceWebhooksV1**](#listecommercewebhooksv1) | **GET** /api/ecommerce/v1/stores/{store_id}/webhooks | List ecommerce webhooks|
|[**rotateAnEcommerceWebhookSecretV1**](#rotateanecommercewebhooksecretv1) | **POST** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id}/rotate-secret | Rotate an ecommerce webhook secret|
|[**sendATestEcommerceWebhookEventV1**](#sendatestecommercewebhookeventv1) | **POST** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id}/test | Send a test ecommerce webhook event|
|[**updateAnEcommerceWebhookV1**](#updateanecommercewebhookv1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/webhooks/{endpoint_id} | Update an ecommerce webhook|

# **createAnEcommerceWebhookV1**
> EcommerceV1WebhookWebhookCreationResource createAnEcommerceWebhookV1(ecommerceV1WebhookStoreRequest)

Create an enabled subscription for your store to receive ecommerce events in external automation systems. Save the whsec_ signing secret securely; it is returned once. Up to ten endpoints, including disabled endpoints, may exist per store. Deliveries follow Standard Webhooks: verify the webhook-id, webhook-timestamp and webhook-signature headers against the raw body with an official Standard Webhooks library before parsing. Events can arrive out of order or more than once; deduplicate by event id.  400: the URL is not a public destination, or webhook_sales_channel_invalid (a channel ID does not belong to this store). 409 codes: webhook_endpoint_limit_reached, webhook_store_inactive, webhook_endpoint_catalog_busy (a catalog change is in progress; retry). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration,
    EcommerceV1WebhookStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let ecommerceV1WebhookStoreRequest: EcommerceV1WebhookStoreRequest; //

const { status, data } = await apiInstance.createAnEcommerceWebhookV1(
    storeId,
    ecommerceV1WebhookStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1WebhookStoreRequest** | **EcommerceV1WebhookStoreRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookCreationResource**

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

# **deleteAnEcommerceWebhookV1**
> CommonSuccessEmptyResource deleteAnEcommerceWebhookV1()

Delete a subscription owned by your store, retaining delivery audit records.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let endpointId: string; //Webhook endpoint ID belonging to this store. (default to undefined)

const { status, data } = await apiInstance.deleteAnEcommerceWebhookV1(
    storeId,
    endpointId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **endpointId** | [**string**] | Webhook endpoint ID belonging to this store. | defaults to undefined|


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
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAnEcommerceWebhookDeliveryV1**
> EcommerceV1WebhookWebhookDeliveryDetailResource getAnEcommerceWebhookDeliveryV1()

Return one delivery with every attempt: receiver status code, duration, the first 2048 bytes of the response and the failure code. 404 webhook_delivery_not_found. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let endpointId: string; //Webhook endpoint ID belonging to this store. (default to undefined)
let deliveryId: string; //Delivery ID from the deliveries list. (default to undefined)

const { status, data } = await apiInstance.getAnEcommerceWebhookDeliveryV1(
    storeId,
    endpointId,
    deliveryId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **endpointId** | [**string**] | Webhook endpoint ID belonging to this store. | defaults to undefined|
| **deliveryId** | [**string**] | Delivery ID from the deliveries list. | defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookDeliveryDetailResource**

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

# **getAnEcommerceWebhookEventPayloadV1**
> EcommerceV1WebhookWebhookEventPayloadResource getAnEcommerceWebhookEventPayloadV1()

Return the full event envelope captured when the event happened, byte for byte as stored. For a truncated delivery this is the full payload its pointer refers to. Never rebuilt from current product or order state. Payloads are kept for 30 days after the event; reading does not extend that. 404 webhook_event_not_found. 410 webhook_payload_expired: the 30-day retention has ended. 503 webhook_payload_unavailable: retry later. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let eventId: string; //Event ID (`msg_` prefix): a delivery `event_id`, or `data.event_id` in a truncated delivery body. (default to undefined)

const { status, data } = await apiInstance.getAnEcommerceWebhookEventPayloadV1(
    storeId,
    eventId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **eventId** | [**string**] | Event ID (&#x60;msg_&#x60; prefix): a delivery &#x60;event_id&#x60;, or &#x60;data.event_id&#x60; in a truncated delivery body. | defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookEventPayloadResource**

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

# **getAnEcommerceWebhookV1**
> EcommerceV1WebhookWebhookResource getAnEcommerceWebhookV1()

Get a subscription owned by your store, without signing secrets.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let endpointId: string; //Webhook endpoint ID belonging to this store. (default to undefined)

const { status, data } = await apiInstance.getAnEcommerceWebhookV1(
    storeId,
    endpointId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **endpointId** | [**string**] | Webhook endpoint ID belonging to this store. | defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookResource**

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

# **listEcommerceWebhookDeliveriesV1**
> EcommerceListEcommerceWebhookDeliveriesV1200Response listEcommerceWebhookDeliveriesV1()

List an endpoint\'s deliveries, newest first, with their status, attempt count, latest error and cancellation reason. Deliveries are not ordered by event time and may repeat an event for a retry. Use it to see whether a receiver got an event and why a delivery failed.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let endpointId: string; //Webhook endpoint ID belonging to this store. (default to undefined)
let page: number; //Page number (optional) (default to undefined)

const { status, data } = await apiInstance.listEcommerceWebhookDeliveriesV1(
    storeId,
    endpointId,
    page
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **endpointId** | [**string**] | Webhook endpoint ID belonging to this store. | defaults to undefined|
| **page** | [**number**] | Page number | (optional) defaults to undefined|


### Return type

**EcommerceListEcommerceWebhookDeliveriesV1200Response**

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

# **listEcommerceWebhookSamplesV1**
> EcommerceV1WebhookWebhookSampleListResource listEcommerceWebhookSamplesV1()

Build example events of one type from the store\'s newest matching orders, fulfillments or products, shaped exactly like real deliveries, for setting up an integration. Orders match by state: `order.paid` by captured or refunded payment, `order.refunded` by refunded payment, `order.cancelled` by cancellation, `order.fulfilled` by fulfilled, shipped or returned fulfillment status; `fulfillment.cancelled` by cancelled fulfillments; `product.deleted` by deleted products, with only their ID. When nothing matches, returns one static example with this store\'s ID. Samples are unsigned and not stored: nothing is sent, no delivery history is added, and `data` is always complete.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let type: 'order.placed' | 'order.paid' | 'order.cancelled' | 'order.refunded' | 'order.fulfilled' | 'fulfillment.created' | 'fulfillment.updated' | 'fulfillment.cancelled' | 'product.created' | 'product.updated' | 'product.deleted'; //Catalog event type to sample. (default to undefined)
let limit: number; //Maximum samples to return (1-10, default 3). The static example is always a single sample. (optional) (default to undefined)

const { status, data } = await apiInstance.listEcommerceWebhookSamplesV1(
    storeId,
    type,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **type** | [**&#39;order.placed&#39; | &#39;order.paid&#39; | &#39;order.cancelled&#39; | &#39;order.refunded&#39; | &#39;order.fulfilled&#39; | &#39;fulfillment.created&#39; | &#39;fulfillment.updated&#39; | &#39;fulfillment.cancelled&#39; | &#39;product.created&#39; | &#39;product.updated&#39; | &#39;product.deleted&#39;**]**Array<&#39;order.placed&#39; &#124; &#39;order.paid&#39; &#124; &#39;order.cancelled&#39; &#124; &#39;order.refunded&#39; &#124; &#39;order.fulfilled&#39; &#124; &#39;fulfillment.created&#39; &#124; &#39;fulfillment.updated&#39; &#124; &#39;fulfillment.cancelled&#39; &#124; &#39;product.created&#39; &#124; &#39;product.updated&#39; &#124; &#39;product.deleted&#39;>** | Catalog event type to sample. | defaults to undefined|
| **limit** | [**number**] | Maximum samples to return (1-10, default 3). The static example is always a single sample. | (optional) defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookSampleListResource**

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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listEcommerceWebhooksV1**
> EcommerceV1WebhookWebhookListResource listEcommerceWebhooksV1()

List your store\'s subscriptions for external automation systems, without signing secrets.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.listEcommerceWebhooksV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookListResource**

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

# **rotateAnEcommerceWebhookSecretV1**
> EcommerceV1WebhookWebhookSecretResource rotateAnEcommerceWebhookSecretV1()

Explicitly rotate the signing secret of an enabled endpoint on an active store. Save the new secret securely. Prior secrets retain their original 24-hour overlap deadlines. Repeated calls create distinct secrets, up to five live secrets. Wait for an old secret to expire at the limit. After a lost response, explicitly rotate again; stored secrets cannot be retrieved. No daily renewal is required.  409 codes: webhook_endpoint_disabled (endpoint is disabled or revoked), webhook_store_inactive, webhook_secret_rotation_limit_reached (five live secrets). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let endpointId: string; //Webhook endpoint ID belonging to this store. (default to undefined)

const { status, data } = await apiInstance.rotateAnEcommerceWebhookSecretV1(
    storeId,
    endpointId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **endpointId** | [**string**] | Webhook endpoint ID belonging to this store. | defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookSecretResource**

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

# **sendATestEcommerceWebhookEventV1**
> EcommerceV1WebhookWebhookTestResource sendATestEcommerceWebhookEventV1(ecommerceV1WebhookSendTestRequest)

Send one signed test event with static example content to the endpoint\'s saved URL and return the receiver\'s answer with the exact payload sent. This is a real HTTP request that can trigger the receiver\'s automation. Signed like real deliveries, with every live signing secret. Disabled endpoints can be tested; testing never enables an endpoint, changes its health, retries, or adds delivery history. A receiver failure or timeout is reported in `test.error` with status 200. 409 codes: webhook_endpoint_revoked, webhook_store_inactive. 429 webhook_test_rate_limited: ten tests per endpoint per minute; retry after `Retry-After` seconds. 503 webhook_test_unavailable: retry later. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration,
    EcommerceV1WebhookSendTestRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let endpointId: string; //Webhook endpoint ID belonging to this store. (default to undefined)
let ecommerceV1WebhookSendTestRequest: EcommerceV1WebhookSendTestRequest; //

const { status, data } = await apiInstance.sendATestEcommerceWebhookEventV1(
    storeId,
    endpointId,
    ecommerceV1WebhookSendTestRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1WebhookSendTestRequest** | **EcommerceV1WebhookSendTestRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **endpointId** | [**string**] | Webhook endpoint ID belonging to this store. | defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookTestResource**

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
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**429** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateAnEcommerceWebhookV1**
> EcommerceV1WebhookWebhookResource updateAnEcommerceWebhookV1(ecommerceV1WebhookUpdateRequest)

Change the receiver, events, channel filter or enabled state. Omitted fields are preserved; a null channel filter restores store-wide delivery. Endpoints disabled automatically after a 410 Gone (receiver_gone) or persistent delivery failures (receiver_failing) resume with enabled: true; events from the disabled period are not sent. Lifecycle-revoked endpoints cannot be enabled again: delete them and create fresh subscriptions after recovery.  400 codes: webhook_destination_not_allowed (the new URL, or the saved URL when enabling, is not a public destination), webhook_sales_channel_invalid. 409 codes: webhook_endpoint_revoked, webhook_store_inactive, webhook_endpoint_catalog_busy (retry). Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommerceWebhooksApi,
    Configuration,
    EcommerceV1WebhookUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommerceWebhooksApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let endpointId: string; //Webhook endpoint ID belonging to this store. (default to undefined)
let ecommerceV1WebhookUpdateRequest: EcommerceV1WebhookUpdateRequest; //

const { status, data } = await apiInstance.updateAnEcommerceWebhookV1(
    storeId,
    endpointId,
    ecommerceV1WebhookUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1WebhookUpdateRequest** | **EcommerceV1WebhookUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **endpointId** | [**string**] | Webhook endpoint ID belonging to this store. | defaults to undefined|


### Return type

**EcommerceV1WebhookWebhookResource**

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

