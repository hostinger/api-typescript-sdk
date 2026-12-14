# EcommerceV1StoreDetailsUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**company_name** | **string** | Legal company name printed on invoices. | [optional] [default to undefined]
**company_email** | **string** | Store contact email. Order notifications go to it and shoppers see it. | [optional] [default to undefined]
**language** | **string** | Store language: a code as returned (e.g. &#x60;EN&#x60;, &#x60;SA&#x60;) or a lowercase ISO 639-1 code, e.g. &#x60;ar&#x60; (Arabic, saved as &#x60;SA&#x60;). | [optional] [default to undefined]
**company_address** | [**EcommerceV1StoreDetailsUpdateRequestCompanyAddress**](EcommerceV1StoreDetailsUpdateRequestCompanyAddress.md) |  | [optional] [default to undefined]
**invoice_logo_url** | **string** | Logo URL: an https image already on the store CDN. Send null or an empty string to remove the logo. | [optional] [default to undefined]
**measurement_system** | **string** | Unit system for product weights and dimensions. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1StoreDetailsUpdateRequest } from '@hostinger/sdk';

const instance: EcommerceV1StoreDetailsUpdateRequest = {
    company_name,
    company_email,
    language,
    company_address,
    invoice_logo_url,
    measurement_system,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
