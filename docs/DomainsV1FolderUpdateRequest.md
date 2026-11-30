# DomainsV1FolderUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Folder name, unique within the account | [optional] [default to undefined]
**sort_order** | **number** | Zero-based position in the folder list. Other folders shift to make room; a value past the end places the folder last. | [optional] [default to undefined]

## Example

```typescript
import { DomainsV1FolderUpdateRequest } from '@hostinger/sdk';

const instance: DomainsV1FolderUpdateRequest = {
    name,
    sort_order,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
