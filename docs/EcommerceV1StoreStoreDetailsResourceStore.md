# EcommerceV1StoreStoreDetailsResourceStore


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Store ID | [optional] [default to undefined]
**company_name** | **string** | Legal company name printed on invoices. | [optional] [default to undefined]
**company_email** | **string** | Store contact email. | [optional] [default to undefined]
**language** | **string** | Store language code. | [optional] [default to undefined]
**company_address** | [**EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress**](EcommerceV1StoreStoreDetailsResourceStoreCompanyAddress.md) |  | [optional] [default to undefined]
**invoice_logo_url** | **string** | Logo URL, or null when the store has none. | [optional] [default to undefined]
**measurement_system** | **string** | Unit system for product weights and dimensions. | [optional] [default to undefined]
**tax_model** | **string** | Whether prices include tax or tax is added at checkout. | [optional] [default to undefined]
**logo_generation_status** | **string** | &#x60;generating&#x60; while a logo is being made for the store; saving a new logo sets &#x60;idle&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { EcommerceV1StoreStoreDetailsResourceStore } from '@hostinger/sdk';

const instance: EcommerceV1StoreStoreDetailsResourceStore = {
    id,
    company_name,
    company_email,
    language,
    company_address,
    invoice_logo_url,
    measurement_system,
    tax_model,
    logo_generation_status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
