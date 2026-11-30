# DomainsV1FolderStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Folder name, unique within the account | [default to undefined]
**sort_order** | **number** | Zero-based position in the folder list. Other folders shift to make room; a value past the end places the folder last. Defaults to the end of the list. | [optional] [default to undefined]

## Example

```typescript
import { DomainsV1FolderStoreRequest } from '@hostinger/sdk';

const instance: DomainsV1FolderStoreRequest = {
    name,
    sort_order,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
