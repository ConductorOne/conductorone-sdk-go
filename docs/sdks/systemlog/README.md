# SystemLog

## Overview

### Available Operations

* [ListEvents](#listevents) - List Events

## ListEvents

ListEvents pulls Events from the ConductorOne system.

 This endpoint should be used to synchronize the
 system log events to external systems.
 Events are ordered by event ID and may be replayed; consumers should
 deduplicate by event ID. Events that arrive after the visibility horizon
 and behind a saved cursor can be missed.

 To synchronize events, send each next_page_token as page_token until
 next_page_token is empty. When polling_checkpoint is present, save the
 latest value after processing the response and send it as page_token on
 the next poll. The checkpoint may be returned even when the list is empty.
 For ongoing polling, omit until and until_event_uid; a checkpoint from a
 bounded traversal retains its original bounds.
 Checkpoint availability depends on the system log reader enabled for the
 tenant; clients should continue to support responses without a checkpoint.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.systemlog.v1.SystemLogService.ListEvents" method="post" path="/api/v1/systemlog/events" -->
```go
package main

import(
	"context"
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
	conductoronesdkgo "github.com/conductorone/conductorone-sdk-go"
	"log"
)

func main() {
    ctx := context.Background()

    s := conductoronesdkgo.New(
        conductoronesdkgo.WithSecurity(shared.Security{
            BearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
            Oauth: "<YOUR_OAUTH_HERE>",
        }),
    )

    res, err := s.SystemLog.ListEvents(ctx, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.SystemLogServiceListEventsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [shared.SystemLogServiceListEventsRequest](../../pkg/models/shared/systemlogservicelisteventsrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                             | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.C1APISystemlogV1SystemLogServiceListEventsResponse](../../pkg/models/operations/c1apisystemlogv1systemlogservicelisteventsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |