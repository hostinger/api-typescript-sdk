# ReachProfilesApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**connectSendingDomainV1**](#connectsendingdomainv1) | **POST** /api/reach/v1/profiles/{profileUuid}/domains | Connect sending domain|
|[**createProfileV1**](#createprofilev1) | **POST** /api/reach/v1/profiles | Create profile|
|[**deleteSendingDomainV1**](#deletesendingdomainv1) | **DELETE** /api/reach/v1/profiles/{profileUuid}/domains | Delete sending domain|
|[**getConnectedSendingDomainV1**](#getconnectedsendingdomainv1) | **GET** /api/reach/v1/profiles/{profileUuid}/domains | Get connected sending domain|
|[**getProfileDomainDNSStatusV1**](#getprofiledomaindnsstatusv1) | **GET** /api/reach/v1/profiles/{profileUuid}/domains/dns-status | Get profile domain DNS status|
|[**getProfileSettingsV1**](#getprofilesettingsv1) | **GET** /api/reach/v1/profiles/{profileUuid}/settings | Get profile settings|
|[**getRemainingPlanLimitsV1**](#getremainingplanlimitsv1) | **GET** /api/reach/v1/profiles/{profileUuid}/limits | Get remaining plan limits|
|[**getSendingDomainSPFStatusV1**](#getsendingdomainspfstatusv1) | **GET** /api/reach/v1/profiles/{profileUuid}/domains/spf | Get sending domain SPF status|
|[**getSendingDomainVerificationsV1**](#getsendingdomainverificationsv1) | **GET** /api/reach/v1/profiles/{profileUuid}/domains/verifications | Get sending domain verifications|
|[**listPlanFeatureAccessV1**](#listplanfeatureaccessv1) | **GET** /api/reach/v1/profiles/{profileUuid}/features | List plan feature access|
|[**listProfilesV1**](#listprofilesv1) | **GET** /api/reach/v1/profiles | List Profiles|
|[**renameProfileV1**](#renameprofilev1) | **PATCH** /api/reach/v1/profiles/{profileUuid} | Rename profile|
|[**updateProfileSettingsV1**](#updateprofilesettingsv1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/settings | Update profile settings|
|[**updateSendingDomainV1**](#updatesendingdomainv1) | **PATCH** /api/reach/v1/profiles/{profileUuid}/domains | Update sending domain|

# **connectSendingDomainV1**
> CommonSuccessEmptyResource connectSendingDomainV1(reachV1ProfilesDomainsConnectRequest)

Connect a sending domain to the profile so emails can be sent from addresses on it.  Connecting does not make the domain ready to send: check the DNS status endpoint next for records that are still missing. A domain the account owns or has already verified connects immediately. Any other domain starts a TXT ownership verification and returns `409`; the domain verifications endpoint lists the TXT record to add, and once the domain is listed there as verified, retry. Returns `409` (`CONNECTED_TO_ANOTHER_PROFILE`) when another of the customer\'s profiles has the domain - to move it, delete it from that profile first. Returns `422` when this profile already has a domain, another customer has it, the domain is blocked, or its ownership cannot be verified. An already connected domain is never replaced; to send from one of its subdomains, update the sending domain instead.  On success the sender address of draft and scheduled campaigns, and of published automation and double opt-in emails, moves onto the new domain in the background, keeping the part before the `@`.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration,
    ReachV1ProfilesDomainsConnectRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let reachV1ProfilesDomainsConnectRequest: ReachV1ProfilesDomainsConnectRequest; //

const { status, data } = await apiInstance.connectSendingDomainV1(
    profileUuid,
    reachV1ProfilesDomainsConnectRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1ProfilesDomainsConnectRequest** | **ReachV1ProfilesDomainsConnectRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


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
|**401** | Unauthenticated response |  -  |
|**409** | Conflict response. &#x60;Retry-After&#x60;, when present, is the number of seconds to wait before retrying. |  * Retry-After - Seconds to wait before retrying the request <br>  |
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createProfileV1**
> ReachV1ProfilesCreatedProfileResource createProfileV1(reachV1ProfilesCreateRequest)

Create a new empty profile (workspace) on one of the customer\'s Reach plans.  Take `resource_id` from a plan in the list profiles endpoint. A plan holds at most `limits.profiles_limit` profiles, and the profiles on one plan share its sending limits. Use this when the customer wants a separate workspace, or when every existing profile is already used by another site, store or sending domain. Returns the new profile\'s `uuid`, which the other Reach endpoints take as `profileUuid`.  Fails with forbidden when the plan is not active or the API token is limited to one profile, with not found when the plan is not the customer\'s, and with `422` when the plan already has the maximum number of profiles. The new profile has no contacts, sending domain, connected site or store - connect them with the connect endpoints. Profiles cannot be deleted through the API.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration,
    ReachV1ProfilesCreateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let reachV1ProfilesCreateRequest: ReachV1ProfilesCreateRequest; //

const { status, data } = await apiInstance.createProfileV1(
    reachV1ProfilesCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1ProfilesCreateRequest** | **ReachV1ProfilesCreateRequest**|  | |


### Return type

**ReachV1ProfilesCreatedProfileResource**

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

# **deleteSendingDomainV1**
> CommonSuccessEmptyResource deleteSendingDomainV1(reachV1ProfilesDomainsDisconnectRequest)

Disconnect the sending domain from the profile.  The domain record is removed, so the profile has no sending domain afterwards and campaigns cannot be sent until a domain is connected again. Sender addresses already stored on campaigns, automations and settings are left untouched and keep pointing at the removed domain. A domain that is not connected to the profile also succeeds, so success is not proof that anything was deleted. DNS records at the DNS provider are not removed. To switch domains, delete this one and connect the new one; to send from a subdomain of the same domain, update the sending domain instead. Confirm the domain with the customer before calling.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration,
    ReachV1ProfilesDomainsDisconnectRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let reachV1ProfilesDomainsDisconnectRequest: ReachV1ProfilesDomainsDisconnectRequest; //

const { status, data } = await apiInstance.deleteSendingDomainV1(
    profileUuid,
    reachV1ProfilesDomainsDisconnectRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1ProfilesDomainsDisconnectRequest** | **ReachV1ProfilesDomainsDisconnectRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getConnectedSendingDomainV1**
> ReachV1ProfilesDomainsSendingDomainResource getConnectedSendingDomainV1()

Get the sending domain connected to the profile, its verification status and any suspended sender addresses.  Campaigns only go out once a domain is connected and active, so this is the cheapest way to check that precondition before building one. A profile with no domain connected returns the same shape with every field set to `null`. For the individual MX, SPF, DKIM and DMARC records behind the status, use the DNS status endpoint. A domain still waiting for ownership verification is not connected yet; the domain verifications endpoint lists its TXT record.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)

const { status, data } = await apiInstance.getConnectedSendingDomainV1(
    profileUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1ProfilesDomainsSendingDomainResource**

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

# **getProfileDomainDNSStatusV1**
> ReachV1ProfilesDomainsDnsStatusResource getProfileDomainDNSStatusV1()

Retrieve the DNS configuration status for a profile\'s domain.  This endpoint reports the state of MX, SPF, DKIM and DMARC records, including the actual records found and the suggested records required for correct email delivery.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)

const { status, data } = await apiInstance.getProfileDomainDNSStatusV1(
    profileUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1ProfilesDomainsDnsStatusResource**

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

# **getProfileSettingsV1**
> ReachV1ProfilesSettingsSettingsResource getProfileSettingsV1()

Get the profile\'s saved sender identity and brand details.  Read the default sender before creating a campaign instead of asking the customer, and reuse the brand fields when generating email content. Any field can be `null` for a profile that never filled its settings in. This does not check that the sending domain is verified, use the connected sending domain endpoint for that.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)

const { status, data } = await apiInstance.getProfileSettingsV1(
    profileUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1ProfilesSettingsSettingsResource**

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

# **getRemainingPlanLimitsV1**
> ReachV1ProfilesPlanLimitsResource getRemainingPlanLimitsV1()

Get how much of the plan is left for the current period.  Two things to keep in mind before you build alerting on this. The period is a calendar month rather than a billing anniversary, so the counters reset on the 1st no matter when the subscription started. And usage is tracked per order, so every profile on the same order shares one pool and reports the same numbers here. Only the current period is available, past usage is not kept.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)

const { status, data } = await apiInstance.getRemainingPlanLimitsV1(
    profileUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1ProfilesPlanLimitsResource**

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

# **getSendingDomainSPFStatusV1**
> ReachV1ProfilesDomainsSpfStatusResource getSendingDomainSPFStatusV1()

Look up the live SPF record of the profile\'s connected sending domain and explain what is wrong with it.  Every `include` and `redirect` is followed. `is_valid` is `false` whenever `errors` is not empty; each error and warning is a machine `code` (for example `spf.multiple_records`, `spf.lookup_limit_exceeded`, `spf.include_no_record`) with the `params` needed to explain it, such as the offending domain. `total_lookups` counts the DNS lookups the record needs against the SPF limit in `lookup_limit`, and `tree` is the expanded record, for pointing at the include that causes a problem.  Use it when the DNS status endpoint reports SPF as not valid, to explain why. The fix itself is the suggested SPF value from the DNS status, which replaces the current record. Returns `422` (`DOMAIN_NOT_FOUND`) when no domain is connected. Read-only: it changes no DNS record and does not check MX, DKIM or DMARC.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)

const { status, data } = await apiInstance.getSendingDomainSPFStatusV1(
    profileUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1ProfilesDomainsSpfStatusResource**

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

# **getSendingDomainVerificationsV1**
> ReachV1ProfilesDomainsVerificationsResource getSendingDomainVerificationsV1()

List the domain ownership verifications of the customer\'s account, grouped into `pending` and `verified`.  Use it after connecting a sending domain returned `409` because its ownership is not verified yet. For a pending domain, the customer adds a TXT record at the root of the domain (name `@`) whose value is the `records` entry of the verification with `type` `TXT`; other verification types can be ignored. Once the domain is listed under `verified`, connect it again with the same domain. DNS changes can take a while to propagate, so a domain still pending right after the record was added may only need another check later. Verification works on the registrable domain, so `mail.example.com` is listed as `example.com`.  The list covers the whole account, not only this profile, and is empty when the token\'s access is limited to some of the account\'s services. It does not start a verification (connecting the domain does) and does not check the sending records; use the DNS status endpoint for those.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)

const { status, data } = await apiInstance.getSendingDomainVerificationsV1(
    profileUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1ProfilesDomainsVerificationsResource**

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

# **listPlanFeatureAccessV1**
> Array<ReachV1ProfilesFeaturesPlanFeatureResource> listPlanFeatureAccessV1()

List which plan features the profile can use.  This is the feature lock matrix, not a usage quota. `available` means the feature can be used right now and `locked` means it is not part of the base plan, so an upgrade is needed. For remaining emails, recipients and AI credits use the limits endpoint instead.  Worth checking before building something that cannot be activated afterwards, such as an automation on a plan without automation activation.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)

const { status, data } = await apiInstance.listPlanFeatureAccessV1(
    profileUuid
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**Array<ReachV1ProfilesFeaturesPlanFeatureResource>**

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

# **listProfilesV1**
> Array<ReachV1ProfilesProfileResource> listProfilesV1()

This endpoint returns the client\'s Reach plans (subscriptions), not profiles. Each plan lists its profiles, from zero up to `limits.profiles_limit`, in its `profiles` array. The plan\'s `status` (`active`, `suspended` or `deleted`) applies to every profile in that plan; profiles have no status of their own. To count profiles, add up the lengths of the `profiles` arrays across all plans.  To add a profile to a plan, use the create profile endpoint with the plan\'s `resource_id`; to rename one, use the rename profile endpoint.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

const { status, data } = await apiInstance.listProfilesV1();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<ReachV1ProfilesProfileResource>**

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

# **renameProfileV1**
> CommonSuccessEmptyResource renameProfileV1(reachV1ProfilesUpdateRequest)

Rename a profile (workspace).  Take `profileUuid` from the list profiles endpoint. The name is only a label shown to the customer: it does not change the profile\'s sending domain, brand details, connected sites, store or contacts. To change the brand details use the update profile settings endpoint. Fails with not found when the profile is not the customer\'s.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration,
    ReachV1ProfilesUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let reachV1ProfilesUpdateRequest: ReachV1ProfilesUpdateRequest; //

const { status, data } = await apiInstance.renameProfileV1(
    profileUuid,
    reachV1ProfilesUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1ProfilesUpdateRequest** | **ReachV1ProfilesUpdateRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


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
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateProfileSettingsV1**
> ReachV1ProfilesSettingsSettingsResource updateProfileSettingsV1(reachV1ProfilesSettingsUpdateRequest)

Change the profile\'s default sender and brand details.  Send only the fields to change: every omitted field keeps its value, and `null` or an empty string clears a text field. The default sender is what campaigns created afterwards start from; existing campaigns keep their own sender. `sender_email` is only the part before the `@`, because Reach combines it with the profile\'s connected sending domain, so an address outside that domain cannot be set. Connecting a sending domain is a separate endpoint and a connected domain cannot be changed here. Returns the settings after the change.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration,
    ReachV1ProfilesSettingsUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let reachV1ProfilesSettingsUpdateRequest: ReachV1ProfilesSettingsUpdateRequest; //

const { status, data } = await apiInstance.updateProfileSettingsV1(
    profileUuid,
    reachV1ProfilesSettingsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1ProfilesSettingsUpdateRequest** | **ReachV1ProfilesSettingsUpdateRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1ProfilesSettingsSettingsResource**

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

# **updateSendingDomainV1**
> ReachV1ProfilesDomainsSendingDomainResource updateSendingDomainV1(reachV1ProfilesDomainsUpdateRequest)

Change which host campaigns are sent from, within the domain already connected to the profile.  `domain` must be the connected domain itself or one of its subdomains, for example from `example.com` to `mail.example.com`, or back. Sending the current value changes nothing. It cannot switch to a different domain: disconnect the domain, then connect the new one.  The change applies at once to everything that sends: the sender address of draft and scheduled campaigns, and of published automation and double opt-in emails, moves onto the new host in the background, keeping the part before the `@`, and new DNS records are set up for it. Until the customer adds the records the new host needs, scheduled campaigns and running automations can fail the sending checks. Confirm the new host with the customer before calling, then check the DNS status endpoint for the records to add. Calling it again with the previous host moves everything back.  Returns `422` when no domain is connected (`DOMAIN_NOT_FOUND`), the connected domain is not active (`DOMAIN_BLOCKED`), the new host is already connected elsewhere (`DOMAIN_ALREADY_EXISTS`), or it is outside the connected domain.

### Example

```typescript
import {
    ReachProfilesApi,
    Configuration,
    ReachV1ProfilesDomainsUpdateRequest
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new ReachProfilesApi(configuration);

let profileUuid: string; //Profile uuid parameter (default to undefined)
let reachV1ProfilesDomainsUpdateRequest: ReachV1ProfilesDomainsUpdateRequest; //

const { status, data } = await apiInstance.updateSendingDomainV1(
    profileUuid,
    reachV1ProfilesDomainsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **reachV1ProfilesDomainsUpdateRequest** | **ReachV1ProfilesDomainsUpdateRequest**|  | |
| **profileUuid** | [**string**] | Profile uuid parameter | defaults to undefined|


### Return type

**ReachV1ProfilesDomainsSendingDomainResource**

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
|**422** | Validation error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

