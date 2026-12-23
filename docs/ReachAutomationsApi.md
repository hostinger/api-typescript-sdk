# ReachAutomationsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addAutomationStepV1**](#addautomationstepv1) | **POST** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps | Add automation step|
|[**changeAutomationStatusV1**](#changeautomationstatusv1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/status | Change automation status|
|[**createAutomationV1**](#createautomationv1) | **POST** /api/reach/v1/profiles/{profileUuid}/automations | Create automation|
|[**deleteAutomationStepV1**](#deleteautomationstepv1) | **DELETE** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps/{stepUuid} | Delete automation step|
|[**getAutomationDetailsV1**](#getautomationdetailsv1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid} | Get automation details|
|[**listAutomationStepsV1**](#listautomationstepsv1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps | List automation steps|
|[**listAutomationsV1**](#listautomationsv1) | **GET** /api/reach/v1/profiles/{profileUuid}/automations | List automations|
|[**updateAutomationStepV1**](#updateautomationstepv1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/automations/{automationUuid}/steps/{stepUuid} | Update automation step|

# **addAutomationStepV1**
> ReachV1AutomationsStepsAutomationStepResource addAutomationStepV1(reachV1AutomationsStepsStoreRequest)

Add a step to the workflow of an automation and get the new step back.  Start an empty workflow with its `trigger` step, sent without `parent_uuid`; an automation has one trigger, so a second one is refused with 422 (change it with the update automation step operation). Attach each following step to the step it follows with `parent_uuid`, the `uuid` returned for that step; after a `decision` step also send `branch`, otherwise 422. Steps can only be added while the automation is not `active`, otherwise the request is refused with 409: pause it first with the change automation status operation, make the changes, then set it back to `active`. A `type` and `value` that do not belong together are refused with 422.

### Example

```typescript
import {
    ReachAutomationsApi,
    Configuration,
    ReachV1AutomationsStepsStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachAutomationsApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let automationUuid: string; //Automation uuid parameter (default to undefined)
let reachV1AutomationsStepsStoreRequest: ReachV1AutomationsStepsStoreRequest; //

const { status, data } = await apiInstance.addAutomationStepV1(
    profileUuid,
    automationUuid,
    reachV1AutomationsStepsStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1AutomationsStepsStoreRequest** | **ReachV1AutomationsStepsStoreRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|
| **automationUuid** | [**string**] | Automation uuid parameter | defaults to undefined|


### Return type

**ReachV1AutomationsStepsAutomationStepResource**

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
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **changeAutomationStatusV1**
> CommonSuccessEmptyResource changeAutomationStatusV1(reachV1AutomationsUpdateStatusRequest)

Turn an automation on, pause it, or move it back to draft.  Setting `active` starts sending real email to every contact who hits the trigger from then on, counted against the plan\'s email limits, and email already sent cannot be taken back. Confirm with the user before turning an automation on. Contacts who matched before activation are not added. Activation needs a connected sending domain, a trigger step and a sender email and template on every `send_email` step, otherwise it is refused with 422 naming what is missing. Pausing is undone by setting `active` again. Steps can only be added, edited or deleted while the automation is not `active`: pause it, change the steps, then set `active` again. Plans without automation activation get 402 for every status, pausing included. Get the automation afterwards to read its new status.

### Example

```typescript
import {
    ReachAutomationsApi,
    Configuration,
    ReachV1AutomationsUpdateStatusRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachAutomationsApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let automationUuid: string; //Automation uuid parameter (default to undefined)
let reachV1AutomationsUpdateStatusRequest: ReachV1AutomationsUpdateStatusRequest; //

const { status, data } = await apiInstance.changeAutomationStatusV1(
    profileUuid,
    automationUuid,
    reachV1AutomationsUpdateStatusRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1AutomationsUpdateStatusRequest** | **ReachV1AutomationsUpdateStatusRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|
| **automationUuid** | [**string**] | Automation uuid parameter | defaults to undefined|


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
|**200** | Success empty response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**402** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createAutomationV1**
> ReachV1AutomationsAutomationResource createAutomationV1(reachV1AutomationsStoreRequest)

Create an automation in a profile. It is saved as a `draft`, so it sends nothing.  Every `type` other than `custom` comes with its whole workflow built from a template (for example `welcome` is a new-contact trigger followed by one email): list its steps, set each email step\'s sender, template and subject with the update automation step operation, then turn it on with the change automation status operation. A `custom` automation starts with no steps: add them with the add automation step operation, the trigger first. `ecommerce_*` types return 404 when the profile has no connected store.

### Example

```typescript
import {
    ReachAutomationsApi,
    Configuration,
    ReachV1AutomationsStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachAutomationsApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let reachV1AutomationsStoreRequest: ReachV1AutomationsStoreRequest; //

const { status, data } = await apiInstance.createAutomationV1(
    profileUuid,
    reachV1AutomationsStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1AutomationsStoreRequest** | **ReachV1AutomationsStoreRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1AutomationsAutomationResource**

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

# **deleteAutomationStepV1**
> CommonSuccessEmptyResource deleteAutomationStepV1()

Permanently delete one step from the workflow of an automation. This cannot be undone, so confirm with the user first.  Deleting a `decision` step also deletes every step in both of its branches, and the step that followed the deleted one is attached to its parent. Steps can only be deleted while the automation is not `active`, otherwise the request is refused with 409: pause it first with the change automation status operation, make the changes, then set it back to `active`. The trigger step cannot be deleted (422): change it with the update automation step operation instead.

### Example

```typescript
import {
    ReachAutomationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachAutomationsApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let automationUuid: string; //Automation uuid parameter (default to undefined)
let stepUuid: string; //Automation step uuid parameter. List the automation steps to find it. (default to undefined)

const { status, data } = await apiInstance.deleteAutomationStepV1(
    profileUuid,
    automationUuid,
    stepUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|
| **automationUuid** | [**string**] | Automation uuid parameter | defaults to undefined|
| **stepUuid** | [**string**] | Automation step uuid parameter. List the automation steps to find it. | defaults to undefined|


### Return type

**CommonSuccessEmptyResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success empty response |  -  |
|**422** | Validation error response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAutomationDetailsV1**
> ReachV1AutomationsAutomationResource getAutomationDetailsV1()

Get a single automation with the counts of contacts that entered it, are moving through it, finished it or failed on the way.  This describes the automation itself. To see the workflow it runs, use the steps endpoint. To turn it on or pause it, use the change automation status operation.

### Example

```typescript
import {
    ReachAutomationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachAutomationsApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let automationUuid: string; //Automation uuid parameter (default to undefined)

const { status, data } = await apiInstance.getAutomationDetailsV1(
    profileUuid,
    automationUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|
| **automationUuid** | [**string**] | Automation uuid parameter | defaults to undefined|


### Return type

**ReachV1AutomationsAutomationResource**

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

# **listAutomationStepsV1**
> Array<ReachV1AutomationsStepsAutomationStepResource> listAutomationStepsV1()

Get the workflow of an automation as a flat list of steps.  The steps form a tree rather than a straight line: follow `parent_uuid` to reconstruct the branches, and use `step_order` to order the steps that share a parent. An automation with no steps yet returns an empty list. Change the workflow with the add, update and delete automation step operations.

### Example

```typescript
import {
    ReachAutomationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachAutomationsApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let automationUuid: string; //Automation uuid parameter (default to undefined)

const { status, data } = await apiInstance.listAutomationStepsV1(
    profileUuid,
    automationUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|
| **automationUuid** | [**string**] | Automation uuid parameter | defaults to undefined|


### Return type

**Array<ReachV1AutomationsStepsAutomationStepResource>**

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

# **listAutomationsV1**
> ReachListAutomationsV1200Response listAutomationsV1()

Get a paginated list of the automations in a profile.  Every automation comes with the counts of contacts that entered it, are moving through it, finished it or failed on the way. Those counts describe the contact journey and are not email engagement metrics - for opens, clicks and unsubscribes use the campaign statistics endpoint instead.

### Example

```typescript
import {
    ReachAutomationsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachAutomationsApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let status: 'active' | 'paused' | 'draft'; //Filter automations by status.  There is no `completed` status. An automation that has finished for every contact still reports `active`. (optional) (default to undefined)
let sortDirection: 'asc' | 'desc'; //Order automations by creation date. Newest first unless set to `asc`. (optional) (default to undefined)
let page: number; //Page number (optional) (default to undefined)
let perPage: number; //Number of items per page (optional) (default to 25)

const { status, data } = await apiInstance.listAutomationsV1(
    profileUuid,
    status,
    sortDirection,
    page,
    perPage
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|
| **status** | [**&#39;active&#39; | &#39;paused&#39; | &#39;draft&#39;**]**Array<&#39;active&#39; &#124; &#39;paused&#39; &#124; &#39;draft&#39;>** | Filter automations by status.  There is no &#x60;completed&#x60; status. An automation that has finished for every contact still reports &#x60;active&#x60;. | (optional) defaults to undefined|
| **sortDirection** | [**&#39;asc&#39; | &#39;desc&#39;**]**Array<&#39;asc&#39; &#124; &#39;desc&#39;>** | Order automations by creation date. Newest first unless set to &#x60;asc&#x60;. | (optional) defaults to undefined|
| **page** | [**number**] | Page number | (optional) defaults to undefined|
| **perPage** | [**number**] | Number of items per page | (optional) defaults to 25|


### Return type

**ReachListAutomationsV1200Response**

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

# **updateAutomationStepV1**
> ReachV1AutomationsStepsAutomationStepResource updateAutomationStepV1(reachV1AutomationsStepsUpdateRequest)

Change the value or configuration of one step and get the updated step back.  `step_config` is merged into the current configuration, so send only the keys to change. A `decision` step keeps `yes_uuid` and `no_uuid` unless sent; a new `condition_type`, or a `preset`, replaces its conditions, `campaign_uuid` and `step_uuid` replace each other, and `email_engagement` resets `logic` to `and` unless sent. Changing `value` must keep the step type (a trigger stays a trigger, otherwise 422) and replaces the whole configuration; a step cannot become a `send_email` step this way (422), so delete it and add a new one. For a `send_email` step you usually set `step_config.params.sender_email`, `template_uuid`, `subject` and `sender_name`; the step always edits its own email, so a `campaign_uuid` is ignored. Steps can only be edited while the automation is not `active`, otherwise the request is refused with 409: pause it first with the change automation status operation, make the changes, then set it back to `active`. The step stays where it is in the workflow: to move it, delete it and add it again.

### Example

```typescript
import {
    ReachAutomationsApi,
    Configuration,
    ReachV1AutomationsStepsUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachAutomationsApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let automationUuid: string; //Automation uuid parameter (default to undefined)
let stepUuid: string; //Automation step uuid parameter. List the automation steps to find it. (default to undefined)
let reachV1AutomationsStepsUpdateRequest: ReachV1AutomationsStepsUpdateRequest; //

const { status, data } = await apiInstance.updateAutomationStepV1(
    profileUuid,
    automationUuid,
    stepUuid,
    reachV1AutomationsStepsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1AutomationsStepsUpdateRequest** | **ReachV1AutomationsStepsUpdateRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|
| **automationUuid** | [**string**] | Automation uuid parameter | defaults to undefined|
| **stepUuid** | [**string**] | Automation step uuid parameter. List the automation steps to find it. | defaults to undefined|


### Return type

**ReachV1AutomationsStepsAutomationStepResource**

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
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

