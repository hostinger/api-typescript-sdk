# DNSV1ZoneRecordUpdateRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name of the record: &#x60;@&#x60; for the domain itself, or a subdomain such as &#x60;www&#x60; | [default to undefined]
**type** | **string** | Type of the record | [default to undefined]
**content** | **string** | Current value of the one record to change, as returned by the zone records list | [default to undefined]
**new_content** | **string** | Value that replaces &#x60;content&#x60; | [default to undefined]
**ttl** | **number** | TTL (Time-To-Live) in seconds for every value of this name and type. Kept when omitted | [optional] [default to undefined]

## Example

```typescript
import { DNSV1ZoneRecordUpdateRequest } from '@hostinger/sdk';

const instance: DNSV1ZoneRecordUpdateRequest = {
    name,
    type,
    content,
    new_content,
    ttl,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
