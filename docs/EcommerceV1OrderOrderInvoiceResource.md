# EcommerceV1OrderOrderInvoiceResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | The invoice ID. | [optional] [default to undefined]
**type** | **string** | &#x60;sale&#x60;, or &#x60;full_cancel&#x60; for a document that cancels the invoice in &#x60;original_invoice_id&#x60;. | [optional] [default to undefined]
**number** | **number** | The invoice\&#39;s position in the store\&#39;s numbering series. | [optional] [default to undefined]
**display_number** | **string** | The invoice number as printed on the document. | [optional] [default to undefined]
**original_invoice_id** | **string** | The invoice a &#x60;full_cancel&#x60; document cancels; null for a sale. | [optional] [default to undefined]
**issued_at** | **string** | When the invoice was issued. | [optional] [default to undefined]
**cancelled_at** | **string** | When the invoice was cancelled, or null. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1OrderOrderInvoiceResource } from '@hostinger/sdk';

const instance: EcommerceV1OrderOrderInvoiceResource = {
    id,
    type,
    number,
    display_number,
    original_invoice_id,
    issued_at,
    cancelled_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
