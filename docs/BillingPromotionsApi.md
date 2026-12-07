# BillingPromotionsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**claimPromotionV1**](#claimpromotionv1) | **POST** /api/billing/v1/promotions/{promotionCode}/claim | Claim promotion|
|[**getClaimablePromotionListV1**](#getclaimablepromotionlistv1) | **GET** /api/billing/v1/promotions | Get claimable promotion list|

# **claimPromotionV1**
> BillingV1SubscriptionTrialSubscriptionResource claimPromotionV1()

Claims a promotion for the current account and creates a trial subscription. This creates a real subscription; confirm with the user before calling.  Use a `code` from the [claimable promotion list endpoint](#tag/billing-promotions). An invalid, expired or fully redeemed code, or one this account has already claimed as many times as the promotion allows, is rejected with `422`.  The response is the new trial subscription; `trial_ends_at` is when the trial ends. It then also appears in the [subscription list endpoint](#tag/billing-subscriptions).  Use this endpoint to start a free trial from a promotion.

### Example

```typescript
import {
    BillingPromotionsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new BillingPromotionsApi(configuration);

let promotionCode: string; //Promotion code, the `code` of a promotion from the claimable promotion list (default to undefined)

const { status, data } = await apiInstance.claimPromotionV1(
    promotionCode
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promotionCode** | [**string**] | Promotion code, the &#x60;code&#x60; of a promotion from the claimable promotion list | defaults to undefined|


### Return type

**BillingV1SubscriptionTrialSubscriptionResource**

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

# **getClaimablePromotionListV1**
> Array<BillingV1PromotionPromotionResource> getClaimablePromotionListV1()

Returns trial promotions the current account can claim right now. Use the `code` with the [claim promotion endpoint](#tag/billing-promotions).  Returns at most 20 promotions, newest first. Each call checks a limited number of promotions, so the list can be incomplete, or empty while claimable promotions exist.  Use this endpoint to find free trials available to your account.

### Example

```typescript
import {
    BillingPromotionsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new BillingPromotionsApi(configuration);

const { status, data } = await apiInstance.getClaimablePromotionListV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<BillingV1PromotionPromotionResource>**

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

