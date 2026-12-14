# EcommerceV1ProductProductExportUrlResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**download_url** | **string** | Downloads the CSV without signing in, until &#x60;expires_at&#x60; and at most 3 times. | [optional] [default to undefined]
**expires_at** | **string** | When &#x60;download_url&#x60; stops working, 15 minutes after it was created. | [optional] [default to undefined]
**product_count** | **number** | How many products the file holds, counted when the link was created. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1ProductProductExportUrlResource } from '@hostinger/sdk';

const instance: EcommerceV1ProductProductExportUrlResource = {
    download_url,
    expires_at,
    product_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
