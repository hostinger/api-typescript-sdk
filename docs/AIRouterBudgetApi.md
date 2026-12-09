# AIRouterBudgetApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAIRouterAccountBudgetV1**](#getairouteraccountbudgetv1) | **GET** /api/ai-router/v1/budget | Get AI Router account budget|
|[**setAIRouterAccountBudgetV1**](#setairouteraccountbudgetv1) | **PUT** /api/ai-router/v1/budget | Set AI Router account budget|

# **getAIRouterAccountBudgetV1**
> AIRouterV1BudgetBudgetResource getAIRouterAccountBudgetV1()

Retrieve the account-wide daily and monthly spend caps in credits (1 credit = $0.01). They apply to all API keys together, on top of each key\'s own caps.  Returns 404 until the account has created its first API key.  Use this endpoint to check how much the account can spend through the AI Router.

### Example

```typescript
import {
    AIRouterBudgetApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterBudgetApi(configuration);

const { status, data } = await apiInstance.getAIRouterAccountBudgetV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**AIRouterV1BudgetBudgetResource**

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

# **setAIRouterAccountBudgetV1**
> AIRouterV1BudgetBudgetResource setAIRouterAccountBudgetV1(aIRouterV1BudgetUpdateRequest)

Set the account-wide daily and monthly spend caps in credits (1 credit = $0.01). They apply to all API keys together, on top of each key\'s own caps.  Send both fields every time: this replaces both caps. Send `0` or `null` to make a cap unlimited. The daily cap must not exceed the monthly cap.  Returns 404 until the account has created its first API key.  Use this endpoint to cap what the whole account can spend through the AI Router.

### Example

```typescript
import {
    AIRouterBudgetApi,
    Configuration,
    AIRouterV1BudgetUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterBudgetApi(configuration);

let aIRouterV1BudgetUpdateRequest: AIRouterV1BudgetUpdateRequest; //

const { status, data } = await apiInstance.setAIRouterAccountBudgetV1(
    aIRouterV1BudgetUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **aIRouterV1BudgetUpdateRequest** | **AIRouterV1BudgetUpdateRequest**|  | |


### Return type

**AIRouterV1BudgetBudgetResource**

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
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

