# HorizonsV1WebsitesStartWebsiteDownloadRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **string** | Which version of the website to download: &#x60;live&#x60; for the published website, &#x60;test&#x60; for the preview in Hostinger AI Builder. Downloading &#x60;test&#x60; stops the preview while it is backed up. | [default to undefined]
**backup_id** | **string** | Download this Live daily backup instead of the website as it is now: an &#x60;id&#x60; from the &#x60;List website backups&#x60; tool. Only with &#x60;version&#x60; &#x60;live&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { HorizonsV1WebsitesStartWebsiteDownloadRequest } from '@hostinger/sdk';

const instance: HorizonsV1WebsitesStartWebsiteDownloadRequest = {
    version,
    backup_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
