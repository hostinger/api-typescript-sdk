# ManagedAppsV1CatalogChannelResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **string** | Messaging channel the bot connects to. Currently &#x60;telegram&#x60; or &#x60;whatsapp&#x60;; more may follow. | [optional] [default to undefined]
**access** | **string** | How you get access to the bot once the channel is connected | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1CatalogChannelResource } from '@hostinger/sdk';

const instance: ManagedAppsV1CatalogChannelResource = {
    channel,
    access,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
