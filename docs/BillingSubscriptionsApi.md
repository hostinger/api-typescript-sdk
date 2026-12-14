# BillingSubscriptionsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**disableAutoRenewalV1**](#disableautorenewalv1) | **DELETE** /api/billing/v1/subscriptions/{subscriptionId}/auto-renewal/disable | Disable auto-renewal|
|[**enableAutoRenewalV1**](#enableautorenewalv1) | **PATCH** /api/billing/v1/subscriptions/{subscriptionId}/auto-renewal/enable | Enable auto-renewal|
|[**estimateSubscriptionUpgradeV1**](#estimatesubscriptionupgradev1) | **POST** /api/billing/v1/subscriptions/{subscriptionId}/upgrade/estimate | Estimate subscription upgrade|
|[**getSubscriptionListV1**](#getsubscriptionlistv1) | **GET** /api/billing/v1/subscriptions | Get subscription list|
|[**renewSubscriptionV1**](#renewsubscriptionv1) | **POST** /api/billing/v1/subscriptions/{subscriptionId}/renew | Renew subscription|
|[**upgradeSubscriptionV1**](#upgradesubscriptionv1) | **POST** /api/billing/v1/subscriptions/{subscriptionId}/upgrade | Upgrade subscription|

# **disableAutoRenewalV1**
> BillingV1SubscriptionSubscriptionResource disableAutoRenewalV1()

Disable auto-renewal for a subscription.  Use this endpoint when disable auto-renewal for a subscription.

### Example

```typescript
import {
    BillingSubscriptionsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new BillingSubscriptionsApi(configuration);

let subscriptionId: string; //Subscription ID (default to undefined)

const { status, data } = await apiInstance.disableAutoRenewalV1(
    subscriptionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **subscriptionId** | [**string**] | Subscription ID | defaults to undefined|


### Return type

**BillingV1SubscriptionSubscriptionResource**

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

# **enableAutoRenewalV1**
> BillingV1SubscriptionSubscriptionResource enableAutoRenewalV1()

Enable auto-renewal for a subscription.  Use this endpoint when enable auto-renewal for a subscription.

### Example

```typescript
import {
    BillingSubscriptionsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new BillingSubscriptionsApi(configuration);

let subscriptionId: string; //Subscription ID (default to undefined)

const { status, data } = await apiInstance.enableAutoRenewalV1(
    subscriptionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **subscriptionId** | [**string**] | Subscription ID | defaults to undefined|


### Return type

**BillingV1SubscriptionSubscriptionResource**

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

# **estimateSubscriptionUpgradeV1**
> BillingV1SubscriptionUpgradeUpgradeEstimateResource estimateSubscriptionUpgradeV1(billingV1SubscriptionUpgradeEstimateRequest)

Estimate the price of upgrading a subscription to another plan.  Use an `item_price_id` from the subscription\'s `upgrade_prices` in the [subscription list endpoint](#tag/billing-subscriptions). The estimate includes discounts, the coupon and tax. The credit for the unused time of the current plan is in `credits_applied` for most plans and in `discount` for others; `amount_due` already accounts for it and is what the [upgrade endpoint](#tag/billing-subscriptions) charges for the same request.  The estimate uses the plan\'s standard upgrade price. Personal offers shown in hPanel do not apply to upgrades made through the API.  A target plan outside `upgrade_prices`, a cancelled subscription, one with unpaid invoices, or an invalid coupon is rejected with `422`.  Use this endpoint to show the customer the price before upgrading.

### Example

```typescript
import {
    BillingSubscriptionsApi,
    Configuration,
    BillingV1SubscriptionUpgradeEstimateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new BillingSubscriptionsApi(configuration);

let subscriptionId: string; //Subscription ID (default to undefined)
let billingV1SubscriptionUpgradeEstimateRequest: BillingV1SubscriptionUpgradeEstimateRequest; //

const { status, data } = await apiInstance.estimateSubscriptionUpgradeV1(
    subscriptionId,
    billingV1SubscriptionUpgradeEstimateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **billingV1SubscriptionUpgradeEstimateRequest** | **BillingV1SubscriptionUpgradeEstimateRequest**|  | |
| **subscriptionId** | [**string**] | Subscription ID | defaults to undefined|


### Return type

**BillingV1SubscriptionUpgradeUpgradeEstimateResource**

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

# **getSubscriptionListV1**
> Array<BillingV1SubscriptionSubscriptionResource> getSubscriptionListV1()

Retrieve a list of all subscriptions associated with your account.  Use this endpoint to monitor active services and billing status.

### Example

```typescript
import {
    BillingSubscriptionsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new BillingSubscriptionsApi(configuration);

const { status, data } = await apiInstance.getSubscriptionListV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<BillingV1SubscriptionSubscriptionResource>**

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

# **renewSubscriptionV1**
> BillingV1OrderOrderResource renewSubscriptionV1()

Create a renewal order for an existing Hostinger subscription.  This endpoint places a renewal order for a single subscription, leveraging the existing billing infrastructure. Use the [subscriptions endpoint](#tag/billing-subscriptions) to look up the `subscriptionId` values available for renewal.  If no payment method is provided, your default payment method will be used automatically.  If the response is `202 Accepted`, the payment is still being processed and the renewal will complete asynchronously once the payment is confirmed.  Use this endpoint to renew any subscription available in your account.

### Example

```typescript
import {
    BillingSubscriptionsApi,
    Configuration,
    BillingV1SubscriptionRenewalRenewRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new BillingSubscriptionsApi(configuration);

let subscriptionId: string; //Subscription ID (default to undefined)
let billingV1SubscriptionRenewalRenewRequest: BillingV1SubscriptionRenewalRenewRequest; // (optional)

const { status, data } = await apiInstance.renewSubscriptionV1(
    subscriptionId,
    billingV1SubscriptionRenewalRenewRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **billingV1SubscriptionRenewalRenewRequest** | **BillingV1SubscriptionRenewalRenewRequest**|  | |
| **subscriptionId** | [**string**] | Subscription ID | defaults to undefined|


### Return type

**BillingV1OrderOrderResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**202** | Payment is being processed, the order will complete asynchronously |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **upgradeSubscriptionV1**
> BillingV1OrderOrderResource upgradeSubscriptionV1(billingV1SubscriptionUpgradeUpgradeRequest)

Upgrade a subscription to another plan and charge the difference. This places a real order and charges the payment method. First call the [upgrade estimate endpoint](#tag/billing-subscriptions) with the same request, show the customer its `amount_due`, and get their confirmation before calling.  Use an `item_price_id` from the subscription\'s `upgrade_prices` in the [subscription list endpoint](#tag/billing-subscriptions).  If no payment method is provided, your default payment method will be used automatically.  The order uses the plan\'s standard upgrade price. Personal offers shown in hPanel do not apply to upgrades made through the API.  A target plan outside `upgrade_prices`, a cancelled subscription, one with unpaid invoices, or an invalid coupon is rejected with `422`.  If the response is `202 Accepted`, the payment is still being processed and the upgrade will complete asynchronously once the payment is confirmed.  Use this endpoint to move a subscription to a higher plan.

### Example

```typescript
import {
    BillingSubscriptionsApi,
    Configuration,
    BillingV1SubscriptionUpgradeUpgradeRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new BillingSubscriptionsApi(configuration);

let subscriptionId: string; //Subscription ID (default to undefined)
let billingV1SubscriptionUpgradeUpgradeRequest: BillingV1SubscriptionUpgradeUpgradeRequest; //

const { status, data } = await apiInstance.upgradeSubscriptionV1(
    subscriptionId,
    billingV1SubscriptionUpgradeUpgradeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **billingV1SubscriptionUpgradeUpgradeRequest** | **BillingV1SubscriptionUpgradeUpgradeRequest**|  | |
| **subscriptionId** | [**string**] | Subscription ID | defaults to undefined|


### Return type

**BillingV1OrderOrderResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**202** | Payment is being processed, the order will complete asynchronously |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

