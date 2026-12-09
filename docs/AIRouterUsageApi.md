# AIRouterUsageApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAIRouterAPIKeyUsageV1**](#getairouterapikeyusagev1) | **GET** /api/ai-router/v1/usage/keys/{keyId} | Get AI Router API key usage|
|[**getAIRouterAccountUsageV1**](#getairouteraccountusagev1) | **GET** /api/ai-router/v1/usage | Get AI Router account usage|

# **getAIRouterAPIKeyUsageV1**
> AIRouterV1UsageUsageStatsResource getAIRouterAPIKeyUsageV1()

Retrieve AI Router usage of a specified API key over a trailing period: requests, errors, token counts, average latency and credits charged (1 credit = $0.01). The response holds totals for the period and hourly or daily buckets, each broken down per model.  Use this endpoint to see what a single application or teammate spends through its key.

### Example

```typescript
import {
    AIRouterUsageApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterUsageApi(configuration);

let keyId: number; //AI Router API key ID (default to undefined)
let period: '1h' | '24h' | '7d' | '30d'; //Trailing time range ending now: `1h` or `24h` (hourly buckets), `7d` or `30d` (daily buckets) (optional) (default to '24h')

const { status, data } = await apiInstance.getAIRouterAPIKeyUsageV1(
    keyId,
    period
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keyId** | [**number**] | AI Router API key ID | defaults to undefined|
| **period** | [**&#39;1h&#39; | &#39;24h&#39; | &#39;7d&#39; | &#39;30d&#39;**]**Array<&#39;1h&#39; &#124; &#39;24h&#39; &#124; &#39;7d&#39; &#124; &#39;30d&#39;>** | Trailing time range ending now: &#x60;1h&#x60; or &#x60;24h&#x60; (hourly buckets), &#x60;7d&#x60; or &#x60;30d&#x60; (daily buckets) | (optional) defaults to '24h'|


### Return type

**AIRouterV1UsageUsageStatsResource**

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
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAIRouterAccountUsageV1**
> AIRouterV1UsageUsageStatsResource getAIRouterAccountUsageV1()

Retrieve AI Router usage of your whole account over a trailing period: requests, errors, token counts, average latency and credits charged (1 credit = $0.01). The response holds totals for the period and hourly or daily buckets, each broken down per model.  Use this endpoint to track spending and traffic across all of your API keys.

### Example

```typescript
import {
    AIRouterUsageApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterUsageApi(configuration);

let period: '1h' | '24h' | '7d' | '30d'; //Trailing time range ending now: `1h` or `24h` (hourly buckets), `7d` or `30d` (daily buckets) (optional) (default to '24h')

const { status, data } = await apiInstance.getAIRouterAccountUsageV1(
    period
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **period** | [**&#39;1h&#39; | &#39;24h&#39; | &#39;7d&#39; | &#39;30d&#39;**]**Array<&#39;1h&#39; &#124; &#39;24h&#39; &#124; &#39;7d&#39; &#124; &#39;30d&#39;>** | Trailing time range ending now: &#x60;1h&#x60; or &#x60;24h&#x60; (hourly buckets), &#x60;7d&#x60; or &#x60;30d&#x60; (daily buckets) | (optional) defaults to '24h'|


### Return type

**AIRouterV1UsageUsageStatsResource**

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
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

