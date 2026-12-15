# ReachV1ProfilesDomainsSpfFindingResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** | Machine code of the problem, such as &#x60;spf.multiple_records&#x60; or &#x60;spf.lookup_limit_exceeded&#x60;. | [optional] [default to undefined]
**params** | **object** | Values that explain the problem, such as the offending &#x60;domain&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1ProfilesDomainsSpfFindingResource } from '@hostinger/sdk';

const instance: ReachV1ProfilesDomainsSpfFindingResource = {
    code,
    params,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
