# ReachV1AutomationsUpdateStatusRequest

Turn an automation on, pause it or move it back to draft

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** | &#x60;active&#x60; starts sending email to contacts who meet the trigger. &#x60;paused&#x60; stops it; contacts already in the workflow wait until it is resumed. &#x60;draft&#x60; takes it back to editing. | [default to undefined]

## Example

```typescript
import { ReachV1AutomationsUpdateStatusRequest } from '@hostinger/sdk';

const instance: ReachV1AutomationsUpdateStatusRequest = {
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
