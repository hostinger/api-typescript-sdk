# HostingV1GitGitAutoDeploymentDetailsResource


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**owner** | **string** | Repository owner login | [default to undefined]
**repository** | **string** | Repository name | [default to undefined]
**branch** | **string** | Deployed branch | [default to undefined]
**installation_uuid** | **string** | Git installation the repository was accessed through | [default to undefined]
**commit** | [**HostingV1GitGitCommitResource**](HostingV1GitGitCommitResource.md) |  | [default to undefined]
**directory** | **string** | Directory under the document root the repository was deployed into; empty for the document root itself | [default to undefined]
**source_directory** | **string** | Folder of the repository that was deployed; empty for the repository root | [optional] [default to undefined]

## Example

```typescript
import { HostingV1GitGitAutoDeploymentDetailsResource } from '@hostinger/sdk';

const instance: HostingV1GitGitAutoDeploymentDetailsResource = {
    owner,
    repository,
    branch,
    installation_uuid,
    commit,
    directory,
    source_directory,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
