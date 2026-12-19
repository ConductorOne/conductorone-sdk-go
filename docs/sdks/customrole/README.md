# CustomRole

## Overview

### Available Operations

* [Analyze](#analyze) - Analyze
* [Create](#create) - Create
* [Delete](#delete) - Delete
* [Get](#get) - Get
* [GetImpactPreview](#getimpactpreview) - Get Impact Preview
* [List](#list) - List
* [ListApprovals](#listapprovals) - List Approvals
* [ListVersions](#listversions) - List Versions
* [PreviewImpact](#previewimpact) - Preview Impact
* [Retire](#retire) - Retire
* [Simulate](#simulate) - Simulate
* [Update](#update) - Update
* [Validate](#validate) - Validate

## Analyze

Analyze a saved version or an unsaved definition and return findings. Never changes state or writes a version.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.Analyze" method="post" path="/api/v1/iam/custom-roles/{custom_role_id}/analyze" -->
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

    res, err := s.CustomRole.Analyze(ctx, operations.C1APICustomRoleV1CustomRoleServiceAnalyzeRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceAnalyzeResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                      | Type                                                                                                                                           | Required                                                                                                                                       | Description                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                                                          | :heavy_check_mark:                                                                                                                             | The context to use for the request.                                                                                                            |
| `request`                                                                                                                                      | [operations.C1APICustomRoleV1CustomRoleServiceAnalyzeRequest](../../pkg/models/operations/c1apicustomrolev1customroleserviceanalyzerequest.md) | :heavy_check_mark:                                                                                                                             | The request object to use for the request.                                                                                                     |
| `opts`                                                                                                                                         | [][operations.Option](../../pkg/models/operations/option.md)                                                                                   | :heavy_minus_sign:                                                                                                                             | The options for this request.                                                                                                                  |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceAnalyzeResponse](../../pkg/models/operations/c1apicustomrolev1customroleserviceanalyzeresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Create

Create a custom role. Writes version 1 as the draft and assigns the ID.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.Create" method="post" path="/api/v1/iam/custom-roles" -->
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

    res, err := s.CustomRole.Create(ctx, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceCreateResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                          | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                              | :heavy_check_mark:                                                                                 | The context to use for the request.                                                                |
| `request`                                                                                          | [shared.CustomRoleServiceCreateRequest](../../pkg/models/shared/customroleservicecreaterequest.md) | :heavy_check_mark:                                                                                 | The request object to use for the request.                                                         |
| `opts`                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                       | :heavy_minus_sign:                                                                                 | The options for this request.                                                                      |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceCreateResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicecreateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Delete

Delete a custom role. Fails while a version is published or while users are assigned, unless remove_bindings is set with a preview.

 Deleting also removes the role's bindings (with remove_bindings) and its assignment entitlement, including the
 entitlement's proxy bindings.

 Refusals specific to this RPC carry an ErrorInfo with domain c1.api.custom_role.v1 and one of these reasons:
   - PUBLISHED_DOCUMENT_NOT_DELETABLE (FailedPrecondition): a version is published; retire it first.
   - BINDINGS_EXIST (FailedPrecondition): users are assigned and remove_bindings is not set. Aborted with the same reason
     when users were assigned while the bindings were being removed.
   - STALE_PREVIEW (FailedPrecondition): the impact preview is out of date.
   - STALE_REVISION (Aborted): the role changed during the call.
   - NON_HUMAN_PRINCIPAL (PermissionDenied): removing bindings needs a human user.
   - BINDINGS_REMOVAL_INCOMPLETE (Unavailable): the delete committed but some bindings were not removed.
   - ENTITLEMENT_REMOVAL_INCOMPLETE (Unavailable): the delete committed but the assignment entitlement was not removed.

 After either Unavailable reason the role is already deleted. Repeat the Delete to finish the removal: the repeat
 returns OK when it finished removing bindings or the entitlement, and NotFound when nothing was left to remove.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.Delete" method="delete" path="/api/v1/iam/custom-roles/{custom_role_id}" -->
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

    res, err := s.CustomRole.Delete(ctx, operations.C1APICustomRoleV1CustomRoleServiceDeleteRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceDeleteResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                    | Type                                                                                                                                         | Required                                                                                                                                     | Description                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                                                        | :heavy_check_mark:                                                                                                                           | The context to use for the request.                                                                                                          |
| `request`                                                                                                                                    | [operations.C1APICustomRoleV1CustomRoleServiceDeleteRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicedeleterequest.md) | :heavy_check_mark:                                                                                                                           | The request object to use for the request.                                                                                                   |
| `opts`                                                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                                                 | :heavy_minus_sign:                                                                                                                           | The options for this request.                                                                                                                |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceDeleteResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicedeleteresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Get

Get a custom role and one of its versions, selected by version number or pointer. Defaults to the latest version.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.Get" method="get" path="/api/v1/iam/custom-roles/{custom_role_id}" -->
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

    res, err := s.CustomRole.Get(ctx, operations.C1APICustomRoleV1CustomRoleServiceGetRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceGetResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                              | Type                                                                                                                                   | Required                                                                                                                               | Description                                                                                                                            |
| -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                                                  | :heavy_check_mark:                                                                                                                     | The context to use for the request.                                                                                                    |
| `request`                                                                                                                              | [operations.C1APICustomRoleV1CustomRoleServiceGetRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicegetrequest.md) | :heavy_check_mark:                                                                                                                     | The request object to use for the request.                                                                                             |
| `opts`                                                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                                                           | :heavy_minus_sign:                                                                                                                     | The options for this request.                                                                                                          |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceGetResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicegetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## GetImpactPreview

Get a stored impact preview with one page of its per-user deltas. Large previews compute as a job;
 poll until state is READY.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.GetImpactPreview" method="get" path="/api/v1/iam/custom-roles/{custom_role_id}/previews/{preview_id}" -->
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

    res, err := s.CustomRole.GetImpactPreview(ctx, operations.C1APICustomRoleV1CustomRoleServiceGetImpactPreviewRequest{
        CustomRoleID: "<id>",
        PreviewID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceGetImpactPreviewResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                        | Type                                                                                                                                                             | Required                                                                                                                                                         | Description                                                                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                                                                                            | :heavy_check_mark:                                                                                                                                               | The context to use for the request.                                                                                                                              |
| `request`                                                                                                                                                        | [operations.C1APICustomRoleV1CustomRoleServiceGetImpactPreviewRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicegetimpactpreviewrequest.md) | :heavy_check_mark:                                                                                                                                               | The request object to use for the request.                                                                                                                       |
| `opts`                                                                                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                     | :heavy_minus_sign:                                                                                                                                               | The options for this request.                                                                                                                                    |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceGetImpactPreviewResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicegetimpactpreviewresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## List

List custom roles, each with the version the pointer selects. Custom roles without that version are omitted.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.List" method="get" path="/api/v1/iam/custom-roles" -->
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

    res, err := s.CustomRole.List(ctx, operations.C1APICustomRoleV1CustomRoleServiceListRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceListResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                | Type                                                                                                                                     | Required                                                                                                                                 | Description                                                                                                                              |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                                                    | :heavy_check_mark:                                                                                                                       | The context to use for the request.                                                                                                      |
| `request`                                                                                                                                | [operations.C1APICustomRoleV1CustomRoleServiceListRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicelistrequest.md) | :heavy_check_mark:                                                                                                                       | The request object to use for the request.                                                                                               |
| `opts`                                                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                                                             | :heavy_minus_sign:                                                                                                                       | The options for this request.                                                                                                            |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceListResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicelistresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListApprovals

List the approvals of a custom role, newest first.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.ListApprovals" method="get" path="/api/v1/iam/custom-roles/{custom_role_id}/approvals" -->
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

    res, err := s.CustomRole.ListApprovals(ctx, operations.C1APICustomRoleV1CustomRoleServiceListApprovalsRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceListApprovalsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                  | Type                                                                                                                                                       | Required                                                                                                                                                   | Description                                                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                                                                      | :heavy_check_mark:                                                                                                                                         | The context to use for the request.                                                                                                                        |
| `request`                                                                                                                                                  | [operations.C1APICustomRoleV1CustomRoleServiceListApprovalsRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicelistapprovalsrequest.md) | :heavy_check_mark:                                                                                                                                         | The request object to use for the request.                                                                                                                 |
| `opts`                                                                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                                                                               | :heavy_minus_sign:                                                                                                                                         | The options for this request.                                                                                                                              |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceListApprovalsResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicelistapprovalsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListVersions

List the versions of a custom role, newest first. The basic view omits the definition and editors.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.ListVersions" method="get" path="/api/v1/iam/custom-roles/{custom_role_id}/versions" -->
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

    res, err := s.CustomRole.ListVersions(ctx, operations.C1APICustomRoleV1CustomRoleServiceListVersionsRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceListVersionsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                | Type                                                                                                                                                     | Required                                                                                                                                                 | Description                                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                                                                    | :heavy_check_mark:                                                                                                                                       | The context to use for the request.                                                                                                                      |
| `request`                                                                                                                                                | [operations.C1APICustomRoleV1CustomRoleServiceListVersionsRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicelistversionsrequest.md) | :heavy_check_mark:                                                                                                                                       | The request object to use for the request.                                                                                                               |
| `opts`                                                                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                                                                             | :heavy_minus_sign:                                                                                                                                       | The options for this request.                                                                                                                            |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceListVersionsResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicelistversionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## PreviewImpact

Compute and store the impact of publishing the draft, retiring the published version or removing the bindings.
 Returns the preview_id that Publish, Retire of the published version and Delete with remove_bindings require.
 A PUBLISH preview fails with BLOCKING_FINDINGS (FailedPrecondition) while the draft has blocking findings, and
 with STALE_DEFINITION when expected_definition_digest is set and the draft has changed.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.PreviewImpact" method="post" path="/api/v1/iam/custom-roles/{custom_role_id}/preview-impact" -->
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

    res, err := s.CustomRole.PreviewImpact(ctx, operations.C1APICustomRoleV1CustomRoleServicePreviewImpactRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServicePreviewImpactResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                  | Type                                                                                                                                                       | Required                                                                                                                                                   | Description                                                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                                                                      | :heavy_check_mark:                                                                                                                                         | The context to use for the request.                                                                                                                        |
| `request`                                                                                                                                                  | [operations.C1APICustomRoleV1CustomRoleServicePreviewImpactRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicepreviewimpactrequest.md) | :heavy_check_mark:                                                                                                                                         | The request object to use for the request.                                                                                                                 |
| `opts`                                                                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                                                                               | :heavy_minus_sign:                                                                                                                                         | The options for this request.                                                                                                                              |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServicePreviewImpactResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicepreviewimpactresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Retire

Retire a version: the draft or the published version. Retiring the published version requires a reason and a
 RETIRE preview and writes an approval; the compiled role then grants nothing, and bindings are kept and shown as
 retired. Retiring a draft discards it: no reason is needed, no access is removed and no approval is written.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.Retire" method="post" path="/api/v1/iam/custom-roles/{custom_role_id}/retire" -->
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

    res, err := s.CustomRole.Retire(ctx, operations.C1APICustomRoleV1CustomRoleServiceRetireRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceRetireResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                    | Type                                                                                                                                         | Required                                                                                                                                     | Description                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                                                        | :heavy_check_mark:                                                                                                                           | The context to use for the request.                                                                                                          |
| `request`                                                                                                                                    | [operations.C1APICustomRoleV1CustomRoleServiceRetireRequest](../../pkg/models/operations/c1apicustomrolev1customroleserviceretirerequest.md) | :heavy_check_mark:                                                                                                                           | The request object to use for the request.                                                                                                   |
| `opts`                                                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                                                 | :heavy_minus_sign:                                                                                                                           | The options for this request.                                                                                                                |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceRetireResponse](../../pkg/models/operations/c1apicustomrolev1customroleserviceretireresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Simulate

Simulate a version for one user: the effective actions, the rule that grants each, and the change against the user's current access.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.Simulate" method="post" path="/api/v1/iam/custom-roles/{custom_role_id}/simulate" -->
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

    res, err := s.CustomRole.Simulate(ctx, operations.C1APICustomRoleV1CustomRoleServiceSimulateRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceSimulateResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                                                                            | :heavy_check_mark:                                                                                                                               | The context to use for the request.                                                                                                              |
| `request`                                                                                                                                        | [operations.C1APICustomRoleV1CustomRoleServiceSimulateRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicesimulaterequest.md) | :heavy_check_mark:                                                                                                                               | The request object to use for the request.                                                                                                       |
| `opts`                                                                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                                                                     | :heavy_minus_sign:                                                                                                                               | The options for this request.                                                                                                                    |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceSimulateResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicesimulateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Update

Update the draft of a custom role. Replaces the draft's content in full; there is no update_mask.
 Edits the draft in place, or starts a new draft from base when none exists.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.Update" method="post" path="/api/v1/iam/custom-roles/{custom_role_id}" -->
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

    res, err := s.CustomRole.Update(ctx, operations.C1APICustomRoleV1CustomRoleServiceUpdateRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceUpdateResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                    | Type                                                                                                                                         | Required                                                                                                                                     | Description                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                                                        | :heavy_check_mark:                                                                                                                           | The context to use for the request.                                                                                                          |
| `request`                                                                                                                                    | [operations.C1APICustomRoleV1CustomRoleServiceUpdateRequest](../../pkg/models/operations/c1apicustomrolev1customroleserviceupdaterequest.md) | :heavy_check_mark:                                                                                                                           | The request object to use for the request.                                                                                                   |
| `opts`                                                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                                                 | :heavy_minus_sign:                                                                                                                           | The options for this request.                                                                                                                |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceUpdateResponse](../../pkg/models/operations/c1apicustomrolev1customroleserviceupdateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Validate

Check the draft, or an unsaved definition, against the blocking analyzers and return the findings. Nothing is
 written: the draft stays editable, and Publish runs the same checks again on the draft it publishes.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleService.Validate" method="post" path="/api/v1/iam/custom-roles/{custom_role_id}/validate" -->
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

    res, err := s.CustomRole.Validate(ctx, operations.C1APICustomRoleV1CustomRoleServiceValidateRequest{
        CustomRoleID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleServiceValidateResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                        | Type                                                                                                                                             | Required                                                                                                                                         | Description                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                                                                            | :heavy_check_mark:                                                                                                                               | The context to use for the request.                                                                                                              |
| `request`                                                                                                                                        | [operations.C1APICustomRoleV1CustomRoleServiceValidateRequest](../../pkg/models/operations/c1apicustomrolev1customroleservicevalidaterequest.md) | :heavy_check_mark:                                                                                                                               | The request object to use for the request.                                                                                                       |
| `opts`                                                                                                                                           | [][operations.Option](../../pkg/models/operations/option.md)                                                                                     | :heavy_minus_sign:                                                                                                                               | The options for this request.                                                                                                                    |

### Response

**[*operations.C1APICustomRoleV1CustomRoleServiceValidateResponse](../../pkg/models/operations/c1apicustomrolev1customroleservicevalidateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |