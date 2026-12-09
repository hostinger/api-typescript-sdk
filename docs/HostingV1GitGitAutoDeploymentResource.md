# HostingV1GitGitAutoDeploymentResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** | Auto-deployment UUID, used to read its logs | [default to undefined]
**state** | **string** | &#x60;deploying&#x60; while the deployment runs, then &#x60;completed&#x60; or &#x60;failed&#x60; | [default to undefined]
**details** | [**HostingV1GitGitAutoDeploymentDetailsResource**](HostingV1GitGitAutoDeploymentDetailsResource.md) |  | [default to undefined]
**error_message** | **string** | Why the deployment failed; null unless &#x60;state&#x60; is &#x60;failed&#x60; | [default to undefined]
**created_at** | **string** | When the deployment started | [default to undefined]
**updated_at** | **string** | When the deployment state last changed | [default to undefined]

## Example

```typescript
import { HostingV1GitGitAutoDeploymentResource } from '@hostinger/sdk';

const instance: HostingV1GitGitAutoDeploymentResource = {
    uuid,
    state,
    details,
    error_message,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
