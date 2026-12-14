# EcommerceV1PrintfulPrintfulConnectionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **boolean** | Whether the store has at least one Printful connection. | [optional] [default to undefined]
**connections** | [**Array&lt;EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner&gt;**](EcommerceV1PrintfulPrintfulConnectionResourceConnectionsInner.md) | The store\&#39;s Printful connections; empty when not connected. | [optional] [default to undefined]
**admin_url** | **string** | The store\&#39;s Printful page in the store admin, where the owner connects or disconnects Printful. Relay it as a link to open. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1PrintfulPrintfulConnectionResource } from '@hostinger/sdk';

const instance: EcommerceV1PrintfulPrintfulConnectionResource = {
    connected,
    connections,
    admin_url,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
