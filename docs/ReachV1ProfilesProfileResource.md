# ReachV1ProfilesProfileResource

A Reach plan (subscription) and the profiles it holds. Despite the schema name, each item is a plan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**limits** | [**ReachV1ProfilesProfileResourceLimits**](ReachV1ProfilesProfileResourceLimits.md) |  | [optional] [default to undefined]
**is_trial** | **boolean** |  | [optional] [default to undefined]
**expires_at** | **string** |  | [optional] [default to undefined]
**resource_id** | **number** |  | [optional] [default to undefined]
**status** | **string** | Plan status: &#x60;active&#x60;, &#x60;suspended&#x60; or &#x60;deleted&#x60;. Applies to every profile in &#x60;profiles&#x60;; profiles have no status of their own. | [optional] [default to undefined]
**profiles** | [**Array&lt;ReachV1ProfilesProfileResourceProfilesInner&gt;**](ReachV1ProfilesProfileResourceProfilesInner.md) | Profiles on this plan, from zero up to &#x60;limits.profiles_limit&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1ProfilesProfileResource } from '@hostinger/sdk';

const instance: ReachV1ProfilesProfileResource = {
    limits,
    is_trial,
    expires_at,
    resource_id,
    status,
    profiles,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
