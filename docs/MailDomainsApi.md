# MailDomainsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**verifyMailDomainOwnershipV1**](#verifymaildomainownershipv1) | **POST** /api/mail/v1/domains/verify-ownership | Verify mail domain ownership|

# **verifyMailDomainOwnershipV1**
> MailV1DomainsDomainOwnershipResource verifyMailDomainOwnershipV1(mailV1SchemaVerifyDomainOwnershipRequestSchema)

Check whether you own a domain before attaching it to a mail order, and get the DNS records that prove ownership when you do not own it yet.  A domain registered in your Hostinger account, or one whose ownership was proven before, returns `is_verified: true` and needs nothing else. For any other domain the response has `is_verified: false` together with a TXT record and a list of nameservers: add the TXT record to the domain\'s DNS zone, or point the domain to the nameservers, then call this endpoint again. Each call re-checks the domain. DNS changes take time to propagate, so wait about a minute between calls.  Once the domain is verified, attach it to the order with the set up order domain endpoint (`POST /api/mail/v1/orders/{orderId}/setup`).

### Example

```typescript
import {
    MailDomainsApi,
    Configuration,
    MailV1SchemaVerifyDomainOwnershipRequestSchema
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new MailDomainsApi(configuration);

let mailV1SchemaVerifyDomainOwnershipRequestSchema: MailV1SchemaVerifyDomainOwnershipRequestSchema; //

const { status, data } = await apiInstance.verifyMailDomainOwnershipV1(
    mailV1SchemaVerifyDomainOwnershipRequestSchema
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **mailV1SchemaVerifyDomainOwnershipRequestSchema** | **MailV1SchemaVerifyDomainOwnershipRequestSchema**|  | |


### Return type

**MailV1DomainsDomainOwnershipResource**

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
|**422** | Error response |  -  |
|**429** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

