# ReachV1ContactsStoreRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **string** | Required when phone is not set. A new contact with an email is subscribed to emails, or is sent a confirmation email when double opt-in is enabled. | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**surname** | **string** |  | [optional] [default to undefined]
**phone** | **string** | Phone number in E.164 format (leading \&quot;+\&quot; then 7-15 digits). Required when email is not set. A new contact without an email is subscribed to WhatsApp, and is skipped when its phone already belongs to a contact. | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**tag_uuids** | **Array&lt;string&gt;** | Existing tags to attach to the created contact | [optional] [default to undefined]
**fields** | [**Array&lt;ReachV1ContactsBulkStoreRequestContactsInnerFieldsInner&gt;**](ReachV1ContactsBulkStoreRequestContactsInnerFieldsInner.md) | Custom field values to set on the contact. When a contact with this email already exists, only fields that have no value yet are filled. Unknown field UUIDs and values that do not match the field type are skipped. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1ContactsStoreRequest } from '@hostinger/sdk';

const instance: ReachV1ContactsStoreRequest = {
    email,
    name,
    surname,
    phone,
    note,
    tag_uuids,
    fields,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
