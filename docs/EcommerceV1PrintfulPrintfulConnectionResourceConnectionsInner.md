# EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The Printful connection ID. | [optional] [default to undefined]
**printful_store_name** | **string** | The name of the connected store in Printful. | [optional] [default to undefined]
**sync_status** | **string** | &#x60;idle&#x60;: never synced. &#x60;in_progress&#x60;: a sync is running. &#x60;synced&#x60;: the last sync finished. &#x60;failed&#x60;: the last sync stopped; start a sync again. | [optional] [default to undefined]
**last_synced_at** | **string** | When the last sync finished; null if it never finished. | [optional] [default to undefined]
**requires_reauth** | **boolean** | Whether Printful rejected the connection: product syncs and new Printful orders fail until the owner reconnects Printful at &#x60;admin_url&#x60;. Products and orders are kept meanwhile. | [optional] [default to undefined]
**reauth_reason** | **string** | Why Printful rejected the connection; null unless &#x60;requires_reauth&#x60; is true. &#x60;refresh_token_invalid&#x60;: Printful revoked the authorization. &#x60;store_not_found&#x60;: the Printful store was removed or is no longer valid. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner } from '@hostinger/sdk';

const instance: EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner = {
    id,
    printful_store_name,
    sync_status,
    last_synced_at,
    requires_reauth,
    reauth_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
