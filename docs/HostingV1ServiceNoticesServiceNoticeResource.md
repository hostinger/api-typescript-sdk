# HostingV1ServiceNoticesServiceNoticeResource

A restriction or suspension on the client\'s hosting

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** | &#x60;recaptcha&#x60;: visitors must pass a check before the website opens. &#x60;temporary_block&#x60;: requests are answered with HTTP 408 for a while. &#x60;ip_drop&#x60;: traffic to the server IP is dropped. &#x60;suspension&#x60;: the website (scope &#x60;vhost&#x60;) or the whole plan (scope &#x60;order&#x60;) is suspended. &#x60;database_restriction&#x60;: the database\&#39;s users cannot connect to it for a while. | [default to undefined]
**reason** | **string** | Latest reason given for it; null when none was given, and for suspensions | [default to undefined]
**note** | **string** | Message from Hostinger about it, in plain text: the latest note given with a restriction, or the explanation of a suspension\&#39;s reason, which can still hold a placeholder Hostinger has no value for, such as [mailbox]. Null when there is none | [default to undefined]
**order_id** | **number** | Order the notice belongs to | [default to undefined]
**scope** | **string** | What it applies to: &#x60;order&#x60; (the whole plan, every hosting account on it), &#x60;account&#x60; (one hosting account, see &#x60;username&#x60;), &#x60;vhost&#x60; (one website, see &#x60;domain&#x60;), &#x60;path&#x60; (one path of a website, see &#x60;domain&#x60; and &#x60;path&#x60;), &#x60;ip&#x60; (the server IP, see &#x60;ip&#x60;) or &#x60;database&#x60; (one database, see &#x60;database&#x60;). | [default to undefined]
**username** | **string** | Hosting account when scope is &#x60;account&#x60;; null otherwise | [default to undefined]
**domain** | **string** | Website when scope is &#x60;vhost&#x60; or &#x60;path&#x60;; null otherwise, and when the website was deleted | [default to undefined]
**path** | **string** | Path of the website when scope is &#x60;path&#x60;; null otherwise | [default to undefined]
**ip** | **string** | Server IP whose traffic is dropped when scope is &#x60;ip&#x60;; null otherwise | [default to undefined]
**database** | **string** | Database when scope is &#x60;database&#x60;; null otherwise | [default to undefined]
**started_at** | **string** | When it started | [default to undefined]
**expires_at** | **string** | When it ends by itself; null when it lasts until it is ended | [default to undefined]
**ended_at** | **string** | When it was ended before it ran out; null otherwise | [default to undefined]
**is_in_effect** | **boolean** | Whether it applies right now | [default to undefined]

## Example

```typescript
import { HostingV1ServiceNoticesServiceNoticeResource } from '@hostinger/sdk';

const instance: HostingV1ServiceNoticesServiceNoticeResource = {
    type,
    reason,
    note,
    order_id,
    scope,
    username,
    domain,
    path,
    ip,
    database,
    started_at,
    expires_at,
    ended_at,
    is_in_effect,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
