# ReachV1AutomationsStoreRequest

Create a draft automation

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**type** | **string** | What kind of workflow this is. Use &#x60;custom&#x60; to build one from scratch. | [default to undefined]
**segment_uuid** | **string** | Purchase segment the automation starts from. Only accepted for &#x60;ecommerce_second_purchase_nudge&#x60;, &#x60;ecommerce_vip_reward&#x60; and &#x60;ecommerce_win_back_lapsed&#x60;. | [optional] [default to undefined]

## Example

```typescript
import { ReachV1AutomationsStoreRequest } from '@hostinger/sdk';

const instance: ReachV1AutomationsStoreRequest = {
    name,
    type,
    segment_uuid,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
