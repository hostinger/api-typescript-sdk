# ReachV1ProfilesCreateRequest

Profile to create on one of the customer\'s Reach plans

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resource_id** | **number** | Resource ID of the plan, as returned by the list profiles endpoint. | [default to undefined]
**name** | **string** | Name shown to the customer. Without it Reach falls back to the brand name or domain. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1ProfilesCreateRequest } from '@hostinger/sdk';

const instance: ReachV1ProfilesCreateRequest = {
    resource_id,
    name,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
