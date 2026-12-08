# ManagedAppsV1CatalogCatalogApplicationDetailsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | Catalog app ID | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**slug** | **string** |  | [optional] [default to undefined]
**category** | **string** |  | [optional] [default to undefined]
**family** | **string** | Product the app belongs to; apps of one family are variants of the same product. Currently &#x60;openclaw&#x60;, &#x60;hermes&#x60;, &#x60;n8n&#x60; or &#x60;paperclip&#x60;; more are added as new apps ship. | [optional] [default to undefined]
**channels** | [**Array&lt;ManagedAppsV1CatalogChannelResource&gt;**](ManagedAppsV1CatalogChannelResource.md) | Array of [&#x60;ManagedApps.V1.Catalog.ChannelResource&#x60;](#model/managedappsv1catalogchannelresource) | [optional] [default to undefined]
**login_username** | **string** | Fixed username for signing in to the app, &#x60;null&#x60; when sign-in needs only the login secret | [optional] [default to undefined]
**version** | **string** | Latest version the catalog offers, &#x60;null&#x60; when the app does not publish one | [optional] [default to undefined]
**documentation_url** | **string** |  | [optional] [default to undefined]
**kb_url** | **string** | Hostinger knowledge base article | [optional] [default to undefined]
**is_recommended** | **boolean** |  | [optional] [default to undefined]
**variables** | [**Array&lt;ManagedAppsV1CatalogVariableResource&gt;**](ManagedAppsV1CatalogVariableResource.md) | Array of [&#x60;ManagedApps.V1.Catalog.VariableResource&#x60;](#model/managedappsv1catalogvariableresource) | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1CatalogCatalogApplicationDetailsResource } from '@hostinger/sdk';

const instance: ManagedAppsV1CatalogCatalogApplicationDetailsResource = {
    id,
    name,
    slug,
    category,
    family,
    channels,
    login_username,
    version,
    documentation_url,
    kb_url,
    is_recommended,
    variables,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
