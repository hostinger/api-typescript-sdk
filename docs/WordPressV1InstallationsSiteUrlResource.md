# WordPressV1InstallationsSiteUrlResource

Addresses a WordPress installation is set to use.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site_url** | **string** | Address the WordPress core files are served from (the &#x60;siteurl&#x60; option). &#x60;null&#x60; when the option holds no valid URL. | [default to undefined]
**home** | **string** | Address visitors open the site at (the &#x60;home&#x60; option). &#x60;null&#x60; when the option holds no valid URL. | [default to undefined]

## Example

```typescript
import { WordPressV1InstallationsSiteUrlResource } from '@hostinger/sdk';

const instance: WordPressV1InstallationsSiteUrlResource = {
    site_url,
    home,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
