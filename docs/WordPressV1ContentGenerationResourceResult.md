# WordPressV1ContentGenerationResourceResult

Generated content, `null` until the status is `completed`. For `image-generation` it is the generated images object; for `post-generation` it is the generated post; for `website-generation` it is the generated website document.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**images** | [**Array&lt;WordPressV1ContentGeneratedImageResource&gt;**](WordPressV1ContentGeneratedImageResource.md) | Generated images, each available at a temporary URL | [default to undefined]
**expires_at** | **string** | Time after which the image URLs stop working. Download the images before then. | [default to undefined]
**title** | **string** | Post title | [default to undefined]
**content** | **string** | Post content as HTML | [default to undefined]
**category** | **string** | Post category, &#x60;null&#x60; when none was generated | [default to undefined]
**seo_keywords** | **Array&lt;string&gt;** | SEO keywords for the post, &#x60;null&#x60; when none were generated | [default to undefined]
**meta_description** | **string** | SEO meta description for the post, &#x60;null&#x60; when none was generated | [default to undefined]
**tags** | **Array&lt;string&gt;** | WordPress tags for the post, &#x60;null&#x60; when none were generated | [default to undefined]

## Example

```typescript
import { WordPressV1ContentGenerationResourceResult } from '@hostinger/sdk';

const instance: WordPressV1ContentGenerationResourceResult = {
    images,
    expires_at,
    title,
    content,
    category,
    seo_keywords,
    meta_description,
    tags,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
