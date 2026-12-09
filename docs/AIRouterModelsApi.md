# AIRouterModelsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAIRouterModelsV1**](#getairoutermodelsv1) | **GET** /api/ai-router/v1/models | Get AI Router models|

# **getAIRouterModelsV1**
> Array<AIRouterV1ModelModelResource> getAIRouterModelsV1()

Retrieve the models available through the AI Router, with their context size, token limits, supported endpoints and parameters, and per-token prices in credits (1 credit = $0.01).  Use this endpoint to pick a model code to call, or to list in an API key\'s `blocked_models`.

### Example

```typescript
import {
    AIRouterModelsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new AIRouterModelsApi(configuration);

const { status, data } = await apiInstance.getAIRouterModelsV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<AIRouterV1ModelModelResource>**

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

