# EcommerceV1InvoiceExportRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from** | **string** | First day of the range, YYYY-MM-DD, inclusive. The range spans at most 366 days. | [default to undefined]
**to** | **string** | Last day of the range, YYYY-MM-DD, inclusive. | [default to undefined]
**time_zone** | **string** | IANA time zone the days are counted in. Defaults to the store\&#39;s time zone, then UTC. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1InvoiceExportRequest } from '@hostinger/sdk';

const instance: EcommerceV1InvoiceExportRequest = {
    from,
    to,
    time_zone,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
