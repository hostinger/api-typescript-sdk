# WordPressV1InstallationsCheckIsValidResultResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**software_id** | **string** | WordPress installation (software) identifier | [optional] [default to undefined]
**is_valid** | **boolean** | Whether WordPress core is intact: its files are present and WordPress loads with plugins and themes skipped. An error in a plugin or theme does not make it false. | [optional] [default to undefined]

## Example

```typescript
import { WordPressV1InstallationsCheckIsValidResultResource } from '@hostinger/sdk';

const instance: WordPressV1InstallationsCheckIsValidResultResource = {
    software_id,
    is_valid,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
