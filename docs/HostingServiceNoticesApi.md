# HostingServiceNoticesApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**listServiceNoticesV1**](#listservicenoticesv1) | **GET** /api/hosting/v1/service-notices | List service notices|

# **listServiceNoticesV1**
> HostingListServiceNoticesV1200Response listServiceNoticesV1()

Returns the restrictions and suspensions on the Web and Cloud hosting plans the authenticated client owns or has full access to. It answers why a website is down, unreachable, suspended or showing a visitor check (captcha), and every parameter is optional.  Each item has a `type`: `recaptcha` (visitors pass a check before the website opens), `temporary_block` (requests are answered with HTTP 408 for a while), `ip_drop` (traffic to the server IP is dropped), `database_restriction` (the database\'s users cannot connect for a while) or `suspension` (one website or the whole plan is suspended). `scope` tells what it applies to, `is_in_effect` whether it applies right now, and `note` carries the message from Hostinger about it; for a suspension it explains the reason when there is a message for it.  Items in effect come first, then the newest. Ended ones are included; suspensions are listed from November 2026. Use `website_domains` to get what affects the given websites: their own items and the plan-wide ones (whole plan, account, server IP, database).

### Example

```typescript
import {
    HostingServiceNoticesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingServiceNoticesApi(configuration);

let page: number; //Page number (optional) (default to undefined)
let perPage: number; //Number of items per page (optional) (default to 25)
let orderIds: Array<number>; //Only notices of these orders (optional) (default to undefined)
let types: Array<'recaptcha' | 'temporary_block' | 'ip_drop' | 'suspension' | 'database_restriction'>; //Only notices of these types (optional) (default to undefined)
let websiteDomains: Array<string>; //Only what affects these websites: the notices on them and every notice of their plans (whole plan, account, server IP and database ones). Exact domains, a leading www. is ignored. At most 10. (optional) (default to undefined)
let isInEffect: boolean; //When true, returns only the notices that apply right now. When false, only the others. When omitted, all. (optional) (default to undefined)

const { status, data } = await apiInstance.listServiceNoticesV1(
    page,
    perPage,
    orderIds,
    types,
    websiteDomains,
    isInEffect
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] | Page number | (optional) defaults to undefined|
| **perPage** | [**number**] | Number of items per page | (optional) defaults to 25|
| **orderIds** | **Array&lt;number&gt;** | Only notices of these orders | (optional) defaults to undefined|
| **types** | **Array<&#39;recaptcha&#39; &#124; &#39;temporary_block&#39; &#124; &#39;ip_drop&#39; &#124; &#39;suspension&#39; &#124; &#39;database_restriction&#39;>** | Only notices of these types | (optional) defaults to undefined|
| **websiteDomains** | **Array&lt;string&gt;** | Only what affects these websites: the notices on them and every notice of their plans (whole plan, account, server IP and database ones). Exact domains, a leading www. is ignored. At most 10. | (optional) defaults to undefined|
| **isInEffect** | [**boolean**] | When true, returns only the notices that apply right now. When false, only the others. When omitted, all. | (optional) defaults to undefined|


### Return type

**HostingListServiceNoticesV1200Response**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

