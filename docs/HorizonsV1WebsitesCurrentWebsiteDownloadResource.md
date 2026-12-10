# HorizonsV1WebsitesCurrentWebsiteDownloadResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**download** | [**HorizonsV1WebsitesWebsiteDownloadResource**](HorizonsV1WebsitesWebsiteDownloadResource.md) |  | [default to undefined]
**next_live_download_at** | **string** | When a new Live download of the website as it is now can be started, or null when it can be started now. Downloads of a daily backup are not limited. | [default to undefined]

## Example

```typescript
import { HorizonsV1WebsitesCurrentWebsiteDownloadResource } from '@hostinger/sdk';

const instance: HorizonsV1WebsitesCurrentWebsiteDownloadResource = {
    download,
    next_live_download_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
