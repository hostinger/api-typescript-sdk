# WordPressV1InstallationsCheckIsValidRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**software_ids** | **Array&lt;string&gt;** | WordPress installation (software) identifiers to check. | [default to undefined]
**force** | **boolean** | Run a fresh check of WordPress core instead of using the cached result. Set to true when troubleshooting, because the cached result can be outdated. | [optional] [default to false]

## Example

```typescript
import { WordPressV1InstallationsCheckIsValidRequest } from '@hostinger/sdk';

const instance: WordPressV1InstallationsCheckIsValidRequest = {
    software_ids,
    force,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
