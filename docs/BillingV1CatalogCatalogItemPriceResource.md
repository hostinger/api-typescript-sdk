# BillingV1CatalogCatalogItemPriceResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Price item ID | [optional] [default to undefined]
**name** | **string** | Price item name | [optional] [default to undefined]
**currency** | **string** | Currency code | [optional] [default to undefined]
**price** | **number** | Renewal price of each later period in cents, excluding VAT | [optional] [default to undefined]
**first_period_price** | **number** | Price of the first period in cents, excluding VAT: what a new order costs before VAT | [optional] [default to undefined]
**period** | **number** | Period | [optional] [default to undefined]
**period_unit** | **string** | Period unit | [optional] [default to undefined]

## Example

```typescript
import { BillingV1CatalogCatalogItemPriceResource } from '@hostinger/sdk';

const instance: BillingV1CatalogCatalogItemPriceResource = {
    id,
    name,
    currency,
    price,
    first_period_price,
    period,
    period_unit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
