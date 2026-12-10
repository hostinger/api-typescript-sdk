# HostingV1CronJobsCreateCronJobRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**time** | **string** | Cron schedule expression (for example \&quot;0 2 * * *\&quot; runs daily at 02:00). | [default to undefined]
**command** | **string** | Command to execute on the schedule. At most 255 characters, where each shell special character (such as &amp; ; | &gt; &lt; * ? $ and brackets) counts as two. | [default to undefined]

## Example

```typescript
import { HostingV1CronJobsCreateCronJobRequest } from '@hostinger/sdk';

const instance: HostingV1CronJobsCreateCronJobRequest = {
    time,
    command,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
