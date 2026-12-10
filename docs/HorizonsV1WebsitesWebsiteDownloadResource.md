# HorizonsV1WebsitesWebsiteDownloadResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**version** | **string** | &#x60;live&#x60; for the published website, &#x60;test&#x60; for the preview | [default to undefined]
**status** | **string** | &#x60;preparing&#x60; while the archive is being made, then &#x60;ready&#x60; with a &#x60;url&#x60;, or &#x60;failed&#x60; with an &#x60;error_code&#x60; | [default to undefined]
**step** | **string** | While &#x60;preparing&#x60;: &#x60;backing_up&#x60; the website, then &#x60;preparing_archive&#x60;. Null otherwise. | [default to undefined]
**started_at** | **string** | When the download was started | [default to undefined]
**url** | **string** | Link to the &#x60;.tar.gz&#x60; archive of the project, set once &#x60;ready&#x60;. It needs no login: anyone who has it can download the website\&#39;s code, its &#x60;.env&#x60; secrets and its database data until &#x60;expires_at&#x60;. | [default to undefined]
**size_bytes** | **number** | Size of the archive in bytes, set once &#x60;ready&#x60; | [default to undefined]
**expires_at** | **string** | When the &#x60;url&#x60; stops working, set once &#x60;ready&#x60; | [default to undefined]
**error_code** | **string** | Why the download &#x60;failed&#x60;, or null. &#x60;backup_busy&#x60;: the website was busy being backed up, and starting the download again in a few minutes may work. &#x60;project_download_failed&#x60;: anything else. | [default to undefined]
**backup_id** | **string** | The daily backup being downloaded, or null when the download took its own backup | [default to undefined]
**backup_created_at** | **string** | When the backup being downloaded was taken, or null | [default to undefined]

## Example

```typescript
import { HorizonsV1WebsitesWebsiteDownloadResource } from '@hostinger/sdk';

const instance: HorizonsV1WebsitesWebsiteDownloadResource = {
    version,
    status,
    step,
    started_at,
    url,
    size_bytes,
    expires_at,
    error_code,
    backup_id,
    backup_created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
