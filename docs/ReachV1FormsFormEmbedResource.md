# ReachV1FormsFormEmbedResource

Code to paste into a website to show this form. Add `script` once to the main template of the site, before the `</body>` tag. For a form, also place `container` wherever the form should appear. A popup needs only `script`, so `container` is null.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**script** | **string** |  | [optional] [default to undefined]
**container** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ReachV1FormsFormEmbedResource } from '@hostinger/sdk';

const instance: ReachV1FormsFormEmbedResource = {
    script,
    container,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
