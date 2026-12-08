# ManagedAppsV1CatalogVariableResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | .env variable name | [optional] [default to undefined]
**label** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**type** | **string** |  | [optional] [default to undefined]
**is_input_visible** | **boolean** | Whether the user is expected to supply this value at setup | [optional] [default to undefined]
**is_required** | **boolean** |  | [optional] [default to undefined]
**role** | **string** | What the variable holds, &#x60;null&#x60; for a variable without a special role | [optional] [default to undefined]
**provider** | **string** | AI provider whose key the variable holds, set only when &#x60;role&#x60; is &#x60;ai_provider_key&#x60;. Currently &#x60;ai-router&#x60;, &#x60;openai&#x60;, &#x60;anthropic&#x60;, &#x60;xai&#x60; or &#x60;gemini&#x60;; more are added as providers ship. | [optional] [default to undefined]
**_default** | **string** | Suggested value: generated for this virtual machine, or the catalog default | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1CatalogVariableResource } from '@hostinger/sdk';

const instance: ManagedAppsV1CatalogVariableResource = {
    name,
    label,
    description,
    type,
    is_input_visible,
    is_required,
    role,
    provider,
    _default,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
