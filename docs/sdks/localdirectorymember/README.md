# LocalDirectoryMember

## Overview

### Available Operations

* [Disable](#disable) - Disable
* [Enable](#enable) - Enable
* [Get](#get) - Get
* [ResetSignIn](#resetsignin) - Reset Sign In
* [Search](#search) - Search

## Disable

Disable disables a member's account in this local directory. If no other directory source
 keeps the user enabled, the user is disabled and active sessions are revoked.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.local_directory.v1.LocalDirectoryMemberService.Disable" method="post" path="/api/v1/local-directory-configs/{directory_app_id}/members/{member_id}/disable" -->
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

    res, err := s.LocalDirectoryMember.Disable(ctx, operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceDisableRequest{
        DirectoryAppID: "<id>",
        MemberID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LocalDirectoryMemberServiceDisableResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                  | Type                                                                                                                                                                       | Required                                                                                                                                                                   | Description                                                                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                                                                                      | :heavy_check_mark:                                                                                                                                                         | The context to use for the request.                                                                                                                                        |
| `request`                                                                                                                                                                  | [operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceDisableRequest](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberservicedisablerequest.md) | :heavy_check_mark:                                                                                                                                                         | The request object to use for the request.                                                                                                                                 |
| `opts`                                                                                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                               | :heavy_minus_sign:                                                                                                                                                         | The options for this request.                                                                                                                                              |

### Response

**[*operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceDisableResponse](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberservicedisableresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Enable

Enable re-enables a disabled member's account in this local directory.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.local_directory.v1.LocalDirectoryMemberService.Enable" method="post" path="/api/v1/local-directory-configs/{directory_app_id}/members/{member_id}/enable" -->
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

    res, err := s.LocalDirectoryMember.Enable(ctx, operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceEnableRequest{
        DirectoryAppID: "<id>",
        MemberID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LocalDirectoryMemberServiceEnableResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                | Type                                                                                                                                                                     | Required                                                                                                                                                                 | Description                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                                                                                    | :heavy_check_mark:                                                                                                                                                       | The context to use for the request.                                                                                                                                      |
| `request`                                                                                                                                                                | [operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceEnableRequest](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberserviceenablerequest.md) | :heavy_check_mark:                                                                                                                                                       | The request object to use for the request.                                                                                                                               |
| `opts`                                                                                                                                                                   | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                             | :heavy_minus_sign:                                                                                                                                                       | The options for this request.                                                                                                                                            |

### Response

**[*operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceEnableResponse](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberserviceenableresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Get

Get returns a single member of a local directory.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.local_directory.v1.LocalDirectoryMemberService.Get" method="get" path="/api/v1/local-directory-configs/{directory_app_id}/members/{member_id}" -->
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

    res, err := s.LocalDirectoryMember.Get(ctx, operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceGetRequest{
        DirectoryAppID: "<id>",
        MemberID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LocalDirectoryMemberServiceGetResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                          | Type                                                                                                                                                               | Required                                                                                                                                                           | Description                                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ctx`                                                                                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                                                                                              | :heavy_check_mark:                                                                                                                                                 | The context to use for the request.                                                                                                                                |
| `request`                                                                                                                                                          | [operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceGetRequest](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberservicegetrequest.md) | :heavy_check_mark:                                                                                                                                                 | The request object to use for the request.                                                                                                                         |
| `opts`                                                                                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                       | :heavy_minus_sign:                                                                                                                                                 | The options for this request.                                                                                                                                      |

### Response

**[*operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceGetResponse](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberservicegetresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ResetSignIn

ResetSignIn revokes a local directory member's existing native sign-in credentials and active sessions,
 and returns a one-time setup link for re-enrolling credentials.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.local_directory.v1.LocalDirectoryMemberService.ResetSignIn" method="post" path="/api/v1/local-directory-configs/{directory_app_id}/members/{member_id}/reset-sign-in" -->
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

    res, err := s.LocalDirectoryMember.ResetSignIn(ctx, operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceResetSignInRequest{
        DirectoryAppID: "<id>",
        MemberID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.LocalDirectoryMemberServiceResetSignInResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                          | Type                                                                                                                                                                               | Required                                                                                                                                                                           | Description                                                                                                                                                                        |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                                                                                                              | :heavy_check_mark:                                                                                                                                                                 | The context to use for the request.                                                                                                                                                |
| `request`                                                                                                                                                                          | [operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceResetSignInRequest](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberserviceresetsigninrequest.md) | :heavy_check_mark:                                                                                                                                                                 | The request object to use for the request.                                                                                                                                         |
| `opts`                                                                                                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                 | The options for this request.                                                                                                                                                      |

### Response

**[*operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceResetSignInResponse](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberserviceresetsigninresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Search

Search lists or searches members of a local directory.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.local_directory.v1.LocalDirectoryMemberService.Search" method="post" path="/api/v1/search/local-directory-members" -->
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

    res, err := s.LocalDirectoryMember.Search(ctx, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.LocalDirectoryMemberServiceSearchResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                              | Type                                                                                                                   | Required                                                                                                               | Description                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                                  | :heavy_check_mark:                                                                                                     | The context to use for the request.                                                                                    |
| `request`                                                                                                              | [shared.LocalDirectoryMemberServiceSearchRequest](../../pkg/models/shared/localdirectorymemberservicesearchrequest.md) | :heavy_check_mark:                                                                                                     | The request object to use for the request.                                                                             |
| `opts`                                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                                           | :heavy_minus_sign:                                                                                                     | The options for this request.                                                                                          |

### Response

**[*operations.C1APILocalDirectoryV1LocalDirectoryMemberServiceSearchResponse](../../pkg/models/operations/c1apilocaldirectoryv1localdirectorymemberservicesearchresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |