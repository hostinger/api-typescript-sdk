# DomainAccessVerifierVerificationsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getDomainVerificationsDIRECT**](#getdomainverificationsdirect) | **GET** /api/v2/direct/verifications/active | Get domain verifications|

# **getDomainVerificationsDIRECT**
> DomainAccessVerifierV2VerificationsActiveVerificationsCollection getDomainVerificationsDIRECT()

Retrieve a list of pending and completed domain verifications.

### Example

```typescript
import {
    DomainAccessVerifierVerificationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new DomainAccessVerifierVerificationsApi(configuration);

let domains: Array<string>; //Domains to get verification details for, e.g. `domains[]=example.com`. (default to undefined)

const { status, data } = await apiInstance.getDomainVerificationsDIRECT(
    domains
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domains** | **Array&lt;string&gt;** | Domains to get verification details for, e.g. &#x60;domains[]&#x3D;example.com&#x60;. | defaults to undefined|


### Return type

**DomainAccessVerifierV2VerificationsActiveVerificationsCollection**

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

