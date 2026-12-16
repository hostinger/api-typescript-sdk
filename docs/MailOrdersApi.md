# MailOrdersApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getOrderPlanV1**](#getorderplanv1) | **GET** /api/mail/v1/orders/{orderId}/plan | Get order plan|
|[**listOrdersV1**](#listordersv1) | **GET** /api/mail/v1/orders | List orders|
|[**setUpOrderDomainV1**](#setuporderdomainv1) | **POST** /api/mail/v1/orders/{orderId}/setup | Set up order domain|

# **getOrderPlanV1**
> MailV1OrdersPlanResource getOrderPlanV1()

Retrieve the plan the given mail order was purchased with, including domain-level and mailbox-level quotas, limits, and protocol availability.

### Example

```typescript
import {
    MailOrdersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new MailOrdersApi(configuration);

let orderId: string; //Order resource ID (default to undefined)

const { status, data } = await apiInstance.getOrderPlanV1(
    orderId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **orderId** | [**string**] | Order resource ID | defaults to undefined|


### Return type

**MailV1OrdersPlanResource**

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

# **listOrdersV1**
> MailListOrdersV1200Response listOrdersV1()

Retrieve a paginated list of mail orders associated with your account.  Use this endpoint to monitor your mail services, including their status, plan, attached domain, and expiration details.

### Example

```typescript
import {
    MailOrdersApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new MailOrdersApi(configuration);

let domain: string; //Filter orders by domain name (exact match) (optional) (default to undefined)
let status: 'pending_setup' | 'active' | 'suspended'; //Filter orders by status (optional) (default to undefined)
let isTrial: boolean; //Filter orders by trial state (optional) (default to undefined)
let sort: 'created_at' | '-created_at' | 'expires_at' | '-expires_at'; //Sort orders by field. Prefix with `-` for descending order. (optional) (default to '-created_at')
let page: number; //Page number (optional) (default to undefined)
let perPage: number; //Number of items per page (optional) (default to 25)

const { status, data } = await apiInstance.listOrdersV1(
    domain,
    status,
    isTrial,
    sort,
    page,
    perPage
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domain** | [**string**] | Filter orders by domain name (exact match) | (optional) defaults to undefined|
| **status** | [**&#39;pending_setup&#39; | &#39;active&#39; | &#39;suspended&#39;**]**Array<&#39;pending_setup&#39; &#124; &#39;active&#39; &#124; &#39;suspended&#39;>** | Filter orders by status | (optional) defaults to undefined|
| **isTrial** | [**boolean**] | Filter orders by trial state | (optional) defaults to undefined|
| **sort** | [**&#39;created_at&#39; | &#39;-created_at&#39; | &#39;expires_at&#39; | &#39;-expires_at&#39;**]**Array<&#39;created_at&#39; &#124; &#39;-created_at&#39; &#124; &#39;expires_at&#39; &#124; &#39;-expires_at&#39;>** | Sort orders by field. Prefix with &#x60;-&#x60; for descending order. | (optional) defaults to '-created_at'|
| **page** | [**number**] | Page number | (optional) defaults to undefined|
| **perPage** | [**number**] | Number of items per page | (optional) defaults to 25|


### Return type

**MailListOrdersV1200Response**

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
|**422** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **setUpOrderDomainV1**
> CommonSuccessEmptyResource setUpOrderDomainV1(mailV1SchemaSetupOrderRequestSchema)

Attach a domain to a mail order that is waiting for setup, which activates the order. A mail plan bought through the billing endpoints starts in the `pending_setup` status without a domain, and mailboxes cannot be created until this step is done.  Find the order with the list orders endpoint (`GET /api/mail/v1/orders`) filtered by `status=pending_setup`; a newly purchased order can take a short while to appear. Once this call succeeds the order is `active` and mailboxes can be created with the create mailbox endpoint (`POST /api/mail/v1/orders/{orderId}/mailboxes`). The domain of an order cannot be changed through the API afterwards, so confirm the order and the domain with the user before calling this endpoint.  The domain must be in your Hostinger account or have its ownership proven. A domain that is neither returns 422 with `ERR_DOMAIN_PENDING_VERIFICATION`: use the verify domain ownership endpoint (`POST /api/mail/v1/domains/verify-ownership`) to get the DNS records to add, then retry once the domain is verified.  Returns 404 when the order does not exist or is not accessible to you, and 409 when the order already has a domain (`ERR_ORDER_SETUP_ALREADY_COMPLETED`) or the domain is already used by another active email service (`ERR_ORDER_EXISTS`).

### Example

```typescript
import {
    MailOrdersApi,
    Configuration,
    MailV1SchemaSetupOrderRequestSchema
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new MailOrdersApi(configuration);

let orderId: string; //Order resource ID (default to undefined)
let mailV1SchemaSetupOrderRequestSchema: MailV1SchemaSetupOrderRequestSchema; //

const { status, data } = await apiInstance.setUpOrderDomainV1(
    orderId,
    mailV1SchemaSetupOrderRequestSchema
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mailV1SchemaSetupOrderRequestSchema** | **MailV1SchemaSetupOrderRequestSchema**|  | |
| **orderId** | [**string**] | Order resource ID | defaults to undefined|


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
|**200** | Success response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**409** | Error response |  -  |
|**422** | Error response |  -  |
|**429** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

