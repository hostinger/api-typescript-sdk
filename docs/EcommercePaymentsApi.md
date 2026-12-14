# EcommercePaymentsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createAPaymentProviderConnectLinkV1**](#createapaymentproviderconnectlinkv1) | **POST** /api/ecommerce/v1/stores/{store_id}/payment-providers/{provider_id}/connect-link | Create a payment provider connect link|
|[**disableTestPaymentMethodV1**](#disabletestpaymentmethodv1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/payment-methods/test | Disable test payment method|
|[**enableManualPaymentMethodV1**](#enablemanualpaymentmethodv1) | **POST** /api/ecommerce/v1/stores/{store_id}/payment-methods/manual | Enable manual payment method|
|[**listStorePaymentProvidersV1**](#liststorepaymentprovidersv1) | **GET** /api/ecommerce/v1/stores/{store_id}/payment-providers | List store payment providers|
|[**removeAPaymentMethodV1**](#removeapaymentmethodv1) | **DELETE** /api/ecommerce/v1/stores/{store_id}/payment-providers/{store_payment_provider_id} | Remove a payment method|
|[**updateAPaymentMethodV1**](#updateapaymentmethodv1) | **PATCH** /api/ecommerce/v1/stores/{store_id}/payment-providers/{store_payment_provider_id} | Update a payment method|

# **createAPaymentProviderConnectLinkV1**
> EcommerceV1PaymentProviderPaymentProviderConnectLinkResource createAPaymentProviderConnectLinkV1()

Create an onboarding link for connecting a payment gateway to the store. Returns the gateway onboarding URL for the merchant to open and a deep-link into the store admin.

### Example

```typescript
import {
    EcommercePaymentsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommercePaymentsApi(configuration);

let storeId: string; //The ID of the store to connect the payment provider to. (default to undefined)
let providerId: string; //The ID of the payment gateway to connect, e.g. stripe. (default to undefined)

const { status, data } = await apiInstance.createAPaymentProviderConnectLinkV1(
    storeId,
    providerId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store to connect the payment provider to. | defaults to undefined|
| **providerId** | [**string**] | The ID of the payment gateway to connect, e.g. stripe. | defaults to undefined|


### Return type

**EcommerceV1PaymentProviderPaymentProviderConnectLinkResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **disableTestPaymentMethodV1**
> EcommerceV1PaymentTestPaymentResource disableTestPaymentMethodV1()

Disable the test payment method so shoppers can no longer place orders without paying. The owner can enable it again in the store admin. 404 when the store has no test payment method.

### Example

```typescript
import {
    EcommercePaymentsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommercePaymentsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)

const { status, data } = await apiInstance.disableTestPaymentMethodV1(
    storeId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|


### Return type

**EcommerceV1PaymentTestPaymentResource**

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

# **enableManualPaymentMethodV1**
> EcommerceV1PaymentManualPaymentResource enableManualPaymentMethodV1(ecommerceV1PaymentEnableManualPaymentRequest)

Enable a manual payment method so the store can accept orders without an online payment provider.

### Example

```typescript
import {
    EcommercePaymentsApi,
    Configuration,
    EcommerceV1PaymentEnableManualPaymentRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommercePaymentsApi(configuration);

let storeId: string; //The ID of the store to enable manual payment for. (default to undefined)
let ecommerceV1PaymentEnableManualPaymentRequest: EcommerceV1PaymentEnableManualPaymentRequest; //

const { status, data } = await apiInstance.enableManualPaymentMethodV1(
    storeId,
    ecommerceV1PaymentEnableManualPaymentRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1PaymentEnableManualPaymentRequest** | **EcommerceV1PaymentEnableManualPaymentRequest**|  | |
| **storeId** | [**string**] | The ID of the store to enable manual payment for. | defaults to undefined|


### Return type

**EcommerceV1PaymentManualPaymentResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Created response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listStorePaymentProvidersV1**
> EcommerceV1PaymentProviderPaymentProviderListResource listStorePaymentProvidersV1()

List a store\'s payment providers, split into providers already connected to the store and gateways available to install. Never exposes gateway credentials, secrets, or configuration.

### Example

```typescript
import {
    EcommercePaymentsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommercePaymentsApi(configuration);

let storeId: string; //The ID of the store to list payment providers for. (default to undefined)
let includeCurrencyUnsupported: boolean; //Include gateways that do not support the store currency in the available list. (optional) (default to undefined)

const { status, data } = await apiInstance.listStorePaymentProvidersV1(
    storeId,
    includeCurrencyUnsupported
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | The ID of the store to list payment providers for. | defaults to undefined|
| **includeCurrencyUnsupported** | [**boolean**] | Include gateways that do not support the store currency in the available list. | (optional) defaults to undefined|


### Return type

**EcommerceV1PaymentProviderPaymentProviderListResource**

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

# **removeAPaymentMethodV1**
> EcommerceV1PaymentProviderPaymentProviderDeletedResource removeAPaymentMethodV1()

Remove one of the store\'s payment methods so shoppers can no longer pay with it. A removed gateway such as Stripe is disconnected and only the owner can reconnect it; a removed manual method loses its title and instructions. This cannot be undone. Removing the last method that can take money returns 409; the test method never counts as one. `store_can_take_payments: false` in the response means the store can no longer take money. 502: a gateway account status could not be read, so nothing was removed; retry shortly. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommercePaymentsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommercePaymentsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let storePaymentProviderId: string; //Payment method ID (`storepp_…`) from `connected[].id` in the payment providers list. (default to undefined)

const { status, data } = await apiInstance.removeAPaymentMethodV1(
    storeId,
    storePaymentProviderId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **storePaymentProviderId** | [**string**] | Payment method ID (&#x60;storepp_…&#x60;) from &#x60;connected[].id&#x60; in the payment providers list. | defaults to undefined|


### Return type

**EcommerceV1PaymentProviderPaymentProviderDeletedResource**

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
|**403** | Error response |  -  |
|**404** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateAPaymentMethodV1**
> EcommerceV1PaymentProviderPaymentProviderUpdateResource updateAPaymentMethodV1(ecommerceV1PaymentProviderUpdateRequest)

Change settings on one of the store\'s payment methods. Send only the fields to change. `title`, `description` and `method_type` apply to manual methods only; `express_checkout_enabled` and `apple_pay_enabled` apply to Stripe only; any other mix returns 400. Switching express checkout on also switches Apple Pay on, and Apple Pay cannot be on while express checkout is off (409). Apple Pay shows only on store domains Apple has verified; sending `apple_pay_enabled: true` again registers the domains in `apple_pay.inactive_domains` again. It does not switch a method on or off and cannot change gateway credentials or accounts. 502: Stripe could not complete the payment domain setup; retry shortly. Errors return the upstream code in `message`, as `[Ecommerce:<code>] <reason>`.

### Example

```typescript
import {
    EcommercePaymentsApi,
    Configuration,
    EcommerceV1PaymentProviderUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new EcommercePaymentsApi(configuration);

let storeId: string; //ID of the store owned by your account. (default to undefined)
let storePaymentProviderId: string; //Payment method ID (`storepp_…`) from `connected[].id` in the payment providers list. (default to undefined)
let ecommerceV1PaymentProviderUpdateRequest: EcommerceV1PaymentProviderUpdateRequest; //

const { status, data } = await apiInstance.updateAPaymentMethodV1(
    storeId,
    storePaymentProviderId,
    ecommerceV1PaymentProviderUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ecommerceV1PaymentProviderUpdateRequest** | **EcommerceV1PaymentProviderUpdateRequest**|  | |
| **storeId** | [**string**] | ID of the store owned by your account. | defaults to undefined|
| **storePaymentProviderId** | [**string**] | Payment method ID (&#x60;storepp_…&#x60;) from &#x60;connected[].id&#x60; in the payment providers list. | defaults to undefined|


### Return type

**EcommerceV1PaymentProviderPaymentProviderUpdateResource**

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

