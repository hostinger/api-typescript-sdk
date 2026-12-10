# ManagedAppsFirewallsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**activateFirewallOnVirtualMachineV1**](#activatefirewallonvirtualmachinev1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/enable | Activate firewall on virtual machine|
|[**addFirewallRuleV1**](#addfirewallrulev1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules | Add firewall rule|
|[**createFirewallV1**](#createfirewallv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls | Create firewall|
|[**deactivateFirewallOnVirtualMachineV1**](#deactivatefirewallonvirtualmachinev1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/disable | Deactivate firewall on virtual machine|
|[**editFirewallRuleV1**](#editfirewallrulev1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules/{ruleId} | Edit firewall rule|
|[**listFirewallsV1**](#listfirewallsv1) | **GET** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls | List firewalls|
|[**removeFirewallRuleV1**](#removefirewallrulev1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId}/rules/{ruleId} | Remove firewall rule|
|[**removeFirewallV1**](#removefirewallv1) | **DELETE** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId} | Remove firewall|
|[**renameFirewallV1**](#renamefirewallv1) | **PUT** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/{firewallId} | Rename firewall|
|[**syncFirewallsV1**](#syncfirewallsv1) | **POST** /api/managed-apps/v1/virtual-machines/{virtualMachineId}/firewalls/sync | Sync firewalls|

# **activateFirewallOnVirtualMachineV1**
> ManagedAppsV1ActionActionResource activateFirewallOnVirtualMachineV1()

Activate a firewall of a Managed apps virtual machine and apply its rules. From then on, inbound traffic that no rule allows is dropped; **a firewall without rules blocks all inbound traffic**, including the app\'s web address. The virtual machine must be running or stopped.  Returns the action that applies the rules. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let firewallId: number; //Firewall ID (default to undefined)

const { status, data } = await apiInstance.activateFirewallOnVirtualMachineV1(
    virtualMachineId,
    firewallId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **firewallId** | [**number**] | Firewall ID | defaults to undefined|


### Return type

**ManagedAppsV1ActionActionResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **addFirewallRuleV1**
> ManagedAppsV1FirewallFirewallResource addFirewallRuleV1(managedAppsV1FirewallRuleStoreRequest)

Add an allow rule to a firewall of a Managed apps virtual machine, up to 100 rules. On an enabled firewall the rule is not applied until you sync the firewalls.  Returns the firewall with its rules.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration,
    ManagedAppsV1FirewallRuleStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let firewallId: number; //Firewall ID (default to undefined)
let managedAppsV1FirewallRuleStoreRequest: ManagedAppsV1FirewallRuleStoreRequest; //

const { status, data } = await apiInstance.addFirewallRuleV1(
    virtualMachineId,
    firewallId,
    managedAppsV1FirewallRuleStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1FirewallRuleStoreRequest** | **ManagedAppsV1FirewallRuleStoreRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **firewallId** | [**number**] | Firewall ID | defaults to undefined|


### Return type

**ManagedAppsV1FirewallFirewallResource**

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

# **createFirewallV1**
> ManagedAppsV1FirewallFirewallResource createFirewallV1(managedAppsV1FirewallStoreRequest)

Create a firewall on a Managed apps virtual machine. The firewall starts disabled and without rules. A virtual machine can have one firewall.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration,
    ManagedAppsV1FirewallStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let managedAppsV1FirewallStoreRequest: ManagedAppsV1FirewallStoreRequest; //

const { status, data } = await apiInstance.createFirewallV1(
    virtualMachineId,
    managedAppsV1FirewallStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1FirewallStoreRequest** | **ManagedAppsV1FirewallStoreRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**ManagedAppsV1FirewallFirewallResource**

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
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deactivateFirewallOnVirtualMachineV1**
> ManagedAppsV1ActionActionResource deactivateFirewallOnVirtualMachineV1()

Deactivate a firewall of a Managed apps virtual machine, keeping its rules. With every firewall deactivated, all inbound traffic is allowed. The virtual machine must be running or stopped.  Returns the action that applies the change. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let firewallId: number; //Firewall ID (default to undefined)

const { status, data } = await apiInstance.deactivateFirewallOnVirtualMachineV1(
    virtualMachineId,
    firewallId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **firewallId** | [**number**] | Firewall ID | defaults to undefined|


### Return type

**ManagedAppsV1ActionActionResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **editFirewallRuleV1**
> ManagedAppsV1FirewallFirewallResource editFirewallRuleV1(managedAppsV1FirewallRuleStoreRequest)

Replace a rule of a firewall of a Managed apps virtual machine. On an enabled firewall the change is not applied until you sync the firewalls.  Returns the firewall with its rules.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration,
    ManagedAppsV1FirewallRuleStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let firewallId: number; //Firewall ID (default to undefined)
let ruleId: number; //Firewall rule ID (default to undefined)
let managedAppsV1FirewallRuleStoreRequest: ManagedAppsV1FirewallRuleStoreRequest; //

const { status, data } = await apiInstance.editFirewallRuleV1(
    virtualMachineId,
    firewallId,
    ruleId,
    managedAppsV1FirewallRuleStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1FirewallRuleStoreRequest** | **ManagedAppsV1FirewallRuleStoreRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **firewallId** | [**number**] | Firewall ID | defaults to undefined|
| **ruleId** | [**number**] | Firewall rule ID | defaults to undefined|


### Return type

**ManagedAppsV1FirewallFirewallResource**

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

# **listFirewallsV1**
> Array<ManagedAppsV1FirewallFirewallResource> listFirewallsV1()

Retrieve the firewalls of a Managed apps virtual machine with their rules.  While any firewall is enabled, inbound traffic that no rule of an enabled firewall allows is dropped: both direct connections to the virtual machine and its web address.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.listFirewallsV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**Array<ManagedAppsV1FirewallFirewallResource>**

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

# **removeFirewallRuleV1**
> ManagedAppsV1FirewallFirewallResource removeFirewallRuleV1()

Delete a rule of a firewall of a Managed apps virtual machine. **The rule cannot be restored.** On an enabled firewall the change is not applied until you sync the firewalls.  Returns the firewall with its rules.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let firewallId: number; //Firewall ID (default to undefined)
let ruleId: number; //Firewall rule ID (default to undefined)

const { status, data } = await apiInstance.removeFirewallRuleV1(
    virtualMachineId,
    firewallId,
    ruleId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **firewallId** | [**number**] | Firewall ID | defaults to undefined|
| **ruleId** | [**number**] | Firewall rule ID | defaults to undefined|


### Return type

**ManagedAppsV1FirewallFirewallResource**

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

# **removeFirewallV1**
> ManagedAppsV1ActionActionResource removeFirewallV1()

Delete a firewall of a Managed apps virtual machine with all its rules, and apply the rules of the firewalls left. **The firewall and its rules cannot be restored.** With no enabled firewall left, all inbound traffic is allowed. The virtual machine must be running or stopped.  Returns the action that applies the change. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let firewallId: number; //Firewall ID (default to undefined)

const { status, data } = await apiInstance.removeFirewallV1(
    virtualMachineId,
    firewallId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **firewallId** | [**number**] | Firewall ID | defaults to undefined|


### Return type

**ManagedAppsV1ActionActionResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **renameFirewallV1**
> ManagedAppsV1FirewallFirewallResource renameFirewallV1(managedAppsV1FirewallStoreRequest)

Rename a firewall of a Managed apps virtual machine.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration,
    ManagedAppsV1FirewallStoreRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)
let firewallId: number; //Firewall ID (default to undefined)
let managedAppsV1FirewallStoreRequest: ManagedAppsV1FirewallStoreRequest; //

const { status, data } = await apiInstance.renameFirewallV1(
    virtualMachineId,
    firewallId,
    managedAppsV1FirewallStoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **managedAppsV1FirewallStoreRequest** | **ManagedAppsV1FirewallStoreRequest**|  | |
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|
| **firewallId** | [**number**] | Firewall ID | defaults to undefined|


### Return type

**ManagedAppsV1FirewallFirewallResource**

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

# **syncFirewallsV1**
> ManagedAppsV1ActionActionResource syncFirewallsV1()

Apply the current rules of every enabled firewall of a Managed apps virtual machine, after rule changes left a firewall not synced. The virtual machine must be running or stopped.  Returns the sync action. Follow it with its ID until it reaches `success` or `error`.

### Example

```typescript
import {
    ManagedAppsFirewallsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ManagedAppsFirewallsApi(configuration);

let virtualMachineId: string; //Virtual machine ID (default to undefined)

const { status, data } = await apiInstance.syncFirewallsV1(
    virtualMachineId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **virtualMachineId** | [**string**] | Virtual machine ID | defaults to undefined|


### Return type

**ManagedAppsV1ActionActionResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Accepted response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

