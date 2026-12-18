# ReachV1FormsFormDetailsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**status** | **string** | A &#x60;paused&#x60; form keeps its template online but stops accepting submissions. | [optional] [default to undefined]
**type** | **string** |  | [optional] [default to undefined]
**has_unpublished_changes** | **boolean** | True when the latest saved design, or for a popup its latest saved settings, is not what visitors get. Take the changes live with the publish form operation, or drop them with the discard form changes operation. | [optional] [default to undefined]
**template** | [**ReachV1FormsFormTemplateDetailsResource**](ReachV1FormsFormTemplateDetailsResource.md) |  | [optional] [default to undefined]
**embed** | [**ReachV1FormsFormEmbedResource**](ReachV1FormsFormEmbedResource.md) |  | [optional] [default to undefined]
**fields** | [**Array&lt;ReachV1FormsFormFieldResource&gt;**](ReachV1FormsFormFieldResource.md) | Custom contact fields the published design submits, in the order they appear. Built-in inputs (email, name, surname, phone) are not listed. Empty when the form has never been published. | [optional] [default to undefined]
**tags** | [**Array&lt;ReachV1FormsFormTagResource&gt;**](ReachV1FormsFormTagResource.md) | Tags applied to every contact this form captures. | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]
**updated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ReachV1FormsFormDetailsResource } from '@hostinger/sdk';

const instance: ReachV1FormsFormDetailsResource = {
    uuid,
    name,
    status,
    type,
    has_unpublished_changes,
    template,
    embed,
    fields,
    tags,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
