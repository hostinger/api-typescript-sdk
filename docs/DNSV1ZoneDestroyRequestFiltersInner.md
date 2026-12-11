# DNSV1ZoneDestroyRequestFiltersInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name of the record | [default to undefined]
**type** | **string** | Type of the record | [default to undefined]
**content** | **string** | Value of the one record to delete, as returned by the zone records list. When omitted, every record with this name and type is deleted. When no record has this value, nothing is deleted and the response is &#x60;404&#x60;. When another value of this name and type is disabled, nothing is deleted and the response is &#x60;409&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { DNSV1ZoneDestroyRequestFiltersInner } from '@hostinger/sdk';

const instance: DNSV1ZoneDestroyRequestFiltersInner = {
    name,
    type,
    content,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
