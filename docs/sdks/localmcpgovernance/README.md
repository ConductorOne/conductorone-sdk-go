# LocalMCPGovernance

## Overview

### Available Operations

* [CheckToolCall](#checktoolcall) - Check Tool Call
* [ReportToolCallResult](#reporttoolcallresult) - Report Tool Call Result

## CheckToolCall

Check a single attempted local tool call. Only ALLOW permits direct use.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.ai_governance.v1.LocalMCPGovernanceService.CheckToolCall" method="post" path="/api/v1/ai-governance/local-mcp/check-tool-call" -->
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

    res, err := s.LocalMCPGovernance.CheckToolCall(ctx, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.CheckToolCallResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `ctx`                                                                          | [context.Context](https://pkg.go.dev/context#Context)                          | :heavy_check_mark:                                                             | The context to use for the request.                                            |
| `request`                                                                      | [shared.CheckToolCallRequest](../../pkg/models/shared/checktoolcallrequest.md) | :heavy_check_mark:                                                             | The request object to use for the request.                                     |
| `opts`                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                   | :heavy_minus_sign:                                                             | The options for this request.                                                  |

### Response

**[*operations.C1APIAiGovernanceV1LocalMCPGovernanceServiceCheckToolCallResponse](../../pkg/models/operations/c1apiaigovernancev1localmcpgovernanceservicechecktoolcallresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ReportToolCallResult

Report metadata observed by a hook. Acceptance does not verify upstream execution.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.ai_governance.v1.LocalMCPGovernanceService.ReportToolCallResult" method="post" path="/api/v1/ai-governance/local-mcp/report-tool-call-result" -->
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

    res, err := s.LocalMCPGovernance.ReportToolCallResult(ctx, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.ReportToolCallResultResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                    | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ctx`                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                        | :heavy_check_mark:                                                                           | The context to use for the request.                                                          |
| `request`                                                                                    | [shared.ReportToolCallResultRequest](../../pkg/models/shared/reporttoolcallresultrequest.md) | :heavy_check_mark:                                                                           | The request object to use for the request.                                                   |
| `opts`                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                 | :heavy_minus_sign:                                                                           | The options for this request.                                                                |

### Response

**[*operations.C1APIAiGovernanceV1LocalMCPGovernanceServiceReportToolCallResultResponse](../../pkg/models/operations/c1apiaigovernancev1localmcpgovernanceservicereporttoolcallresultresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |