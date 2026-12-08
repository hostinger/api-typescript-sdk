# ManagedAppsV1ActionActionResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **number** | Action ID | [optional] [default to undefined]
**virtual_machine_id** | **string** | Virtual machine ID | [optional] [default to undefined]
**action** | **string** | What the action does, such as &#x60;virtual_machine_restart&#x60; or &#x60;docker_compose_restart&#x60; | [optional] [default to undefined]
**state** | **string** | &#x60;success&#x60; and &#x60;error&#x60; are final; the other states mean the action is queued or running | [optional] [default to undefined]
**created_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ManagedAppsV1ActionActionResource } from '@hostinger/sdk';

const instance: ManagedAppsV1ActionActionResource = {
    id,
    virtual_machine_id,
    action,
    state,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
