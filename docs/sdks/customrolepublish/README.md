# CustomRolePublish

## Overview

### Available Operations

* [Publish](#publish) - Publish

## Publish

Publish the draft against a server-issued impact preview and record the approval. Publish runs the blocking
 checks itself and fails with BLOCKING_FINDINGS (FailedPrecondition, findings attached) when any are found.
 STALE_DEFINITION (FailedPrecondition) means the draft changed since expected_definition_digest was read.
 The handler rejects non-human users with PermissionDenied, because hiding a tool is discovery-only.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRolePublishService.Publish" method="post" path="/api/v1/iam/custom-roles/{custom_role_id}/publish" -->
```go
package main

import(
	"context"
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
	conductoronesdkgo "github.com/conductorone/conductorone-sdk-go"
	"github.com/conductorone/conductorone-sdk-go/pkg/models/operations"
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

    res, err := s.CustomRolePublish.Publish(ctx, operations.C1APICustomRoleV1CustomRolePublishServicePublishRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServicePublishResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                    | Type                                                                                                                                                         | Required                                                                                                                                                     | Description                                                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                                                                        | :heavy_check_mark:                                                                                                                                           | The context to use for the request.                                                                                                                          |
| `request`                                                                                                                                                    | [operations.C1APICustomRoleV1CustomRolePublishServicePublishRequest](../../pkg/models/operations/c1apicustomrolev1customrolepublishservicepublishrequest.md) | :heavy_check_mark:                                                                                                                                           | The request object to use for the request.                                                                                                                   |
| `opts`                                                                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                 | :heavy_minus_sign:                                                                                                                                           | The options for this request.                                                                                                                                |

### Response

**[*operations.C1APICustomRoleV1CustomRolePublishServicePublishResponse](../../pkg/models/operations/c1apicustomrolev1customrolepublishservicepublishresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |