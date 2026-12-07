# HostingJobsApi

All URIs are relative to *https://developers.hostinger.com*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getJobStatusV1**](#getjobstatusv1) | **GET** /api/hosting/v1/jobs/{job_id} | Get job status|

# **getJobStatusV1**
> HostingV1JobsJobResource getJobStatusV1()

Get the status of a queued operation by its `job_id`. An endpoint that queues an operation, such as `Update WordPress core` or `Toggle maintenance mode`, returns the `job_id` in its 202 response, or in its 409 response when the same operation is already queued or running.  `status` moves from `queued` to `running`, then ends as `succeeded` or `failed`. Poll every few seconds until it is `succeeded` or `failed`. A `failed` job carries the reason in `error.message`.  The status stays available for a limited time after the operation finishes. After that, and for an unknown job ID, the endpoint returns 404.

### Example

```typescript
import {
    HostingJobsApi,
    Configuration
} from '@hostinger/sdk';

const configuration = new Configuration();
const apiInstance = new HostingJobsApi(configuration);

let jobId: string; //Job ID returned when the operation was started (default to undefined)

const { status, data } = await apiInstance.getJobStatusV1(
    jobId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **jobId** | [**string**] | Job ID returned when the operation was started | defaults to undefined|


### Return type

**HostingV1JobsJobResource**

### Authorization

[apiToken](../README.md#apiToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Success response |  -  |
|**401** | Unauthenticated response |  -  |
|**404** | Error response |  -  |
|**500** | Error response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

