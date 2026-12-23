# ReachV1AutomationsStepsUpdateRequest

Change the value or configuration of an automation step. Send at least one field.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **string** | The concrete trigger, action, decision or delay this step performs. It must keep the step type: a trigger stays a trigger. | [optional] [default to undefined]
**step_config** | **object** | Configuration keys to change, returned as &#x60;config&#x60; when you list the steps. It is merged into the current configuration (see the operation for the &#x60;decision&#x60; keys that replace each other), unless &#x60;value&#x60; changes too, which replaces the whole configuration. The shape depends on the step value: see the add automation step operation for examples, and list the automation steps to see the current configuration. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1AutomationsStepsUpdateRequest } from '@hostinger/sdk';

const instance: ReachV1AutomationsStepsUpdateRequest = {
    value,
    step_config,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
