# ManagedAppsV1ApplicationLogEntryResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**timestamp** | **string** | When the container printed the line; empty for notes such as a truncation notice | [optional] [default to undefined]
**line** | **string** | Log line without colour codes | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1ApplicationLogEntryResource } from '@hostinger/sdk';

const instance: ManagedAppsV1ApplicationLogEntryResource = {
    timestamp,
    line,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
