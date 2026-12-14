# EcommerceV1InvoiceInvoiceExportResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**archive_id** | **string** | The archive ID. | [optional] [default to undefined]
**status** | **string** | &#x60;queued&#x60;: the archive is being prepared. &#x60;already_queued&#x60;: the same range was requested recently and that archive is still on its way; nothing new was queued. | [optional] [default to undefined]
**from** | **string** | First day of the range. | [optional] [default to undefined]
**to** | **string** | Last day of the range. | [optional] [default to undefined]
**time_zone** | **string** | The time zone the days were counted in. | [optional] [default to undefined]
**document_count** | **number** | How many invoices the store issued in the range, including cancellation documents. | [optional] [default to undefined]
**link_valid_hours** | **number** | How long the emailed download link works, in hours. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1InvoiceInvoiceExportResource } from '@hostinger/sdk';

const instance: EcommerceV1InvoiceInvoiceExportResource = {
    archive_id,
    status,
    from,
    to,
    time_zone,
    document_count,
    link_valid_hours,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
