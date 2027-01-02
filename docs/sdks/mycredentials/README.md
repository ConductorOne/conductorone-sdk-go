# MyCredentials

## Overview

### Available Operations

* [Delete](#delete) - Delete
* [FinishEnrollment](#finishenrollment) - Finish Enrollment
* [List](#list) - List
* [StartEnrollment](#startenrollment) - Start Enrollment
* [Update](#update) - Update

## Delete

Delete revokes an enrolled credential when anti-lockout policy permits. Requires an interactive browser sign-in within the last five minutes; delegated credentials cannot revoke sign-in methods.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.credential.v1.MyCredentialsService.Delete" method="delete" path="/api/v1/my-credentials/{credential_id}" -->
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

    res, err := s.MyCredentials.Delete(ctx, operations.C1APICredentialV1MyCredentialsServiceDeleteRequest{
        CredentialID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MyCredentialsServiceDeleteResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                          | Type                                                                                                                                               | Required                                                                                                                                           | Description                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                                                                              | :heavy_check_mark:                                                                                                                                 | The context to use for the request.                                                                                                                |
| `request`                                                                                                                                          | [operations.C1APICredentialV1MyCredentialsServiceDeleteRequest](../../pkg/models/operations/c1apicredentialv1mycredentialsservicedeleterequest.md) | :heavy_check_mark:                                                                                                                                 | The request object to use for the request.                                                                                                         |
| `opts`                                                                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                                                                       | :heavy_minus_sign:                                                                                                                                 | The options for this request.                                                                                                                      |

### Response

**[*operations.C1APICredentialV1MyCredentialsServiceDeleteResponse](../../pkg/models/operations/c1apicredentialv1mycredentialsservicedeleteresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## FinishEnrollment

FinishEnrollment verifies and saves the new credential. Requires the same interactive browser session that started enrollment and a sign-in within the last five minutes.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.credential.v1.MyCredentialsService.FinishEnrollment" method="post" path="/api/v1/my-credentials/enrollments/{ceremony_id}/finish" -->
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

    res, err := s.MyCredentials.FinishEnrollment(ctx, operations.C1APICredentialV1MyCredentialsServiceFinishEnrollmentRequest{
        CeremonyID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MyCredentialsServiceFinishEnrollmentResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                              | Type                                                                                                                                                                   | Required                                                                                                                                                               | Description                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                                                                                  | :heavy_check_mark:                                                                                                                                                     | The context to use for the request.                                                                                                                                    |
| `request`                                                                                                                                                              | [operations.C1APICredentialV1MyCredentialsServiceFinishEnrollmentRequest](../../pkg/models/operations/c1apicredentialv1mycredentialsservicefinishenrollmentrequest.md) | :heavy_check_mark:                                                                                                                                                     | The request object to use for the request.                                                                                                                             |
| `opts`                                                                                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                           | :heavy_minus_sign:                                                                                                                                                     | The options for this request.                                                                                                                                          |

### Response

**[*operations.C1APICredentialV1MyCredentialsServiceFinishEnrollmentResponse](../../pkg/models/operations/c1apicredentialv1mycredentialsservicefinishenrollmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## List

List returns the authenticated user's enrolled native sign-in credentials and self-management capabilities.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.credential.v1.MyCredentialsService.List" method="get" path="/api/v1/my-credentials" -->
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

    res, err := s.MyCredentials.List(ctx)
    if err != nil {
        log.Fatal(err)
    }
    if res.MyCredentialsServiceListResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                    | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `ctx`                                                        | [context.Context](https://pkg.go.dev/context#Context)        | :heavy_check_mark:                                           | The context to use for the request.                          |
| `opts`                                                       | [][operations.Option](../../pkg/models/operations/option.md) | :heavy_minus_sign:                                           | The options for this request.                                |

### Response

**[*operations.C1APICredentialV1MyCredentialsServiceListResponse](../../pkg/models/operations/c1apicredentialv1mycredentialsservicelistresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## StartEnrollment

StartEnrollment starts enrolling a new passkey or authenticator app. Requires an interactive browser sign-in within the last five minutes; delegated credentials cannot enroll sign-in methods.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.credential.v1.MyCredentialsService.StartEnrollment" method="post" path="/api/v1/my-credentials/enrollments" -->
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

    res, err := s.MyCredentials.StartEnrollment(ctx, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.MyCredentialsServiceStartEnrollmentResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                  | Type                                                                                                                       | Required                                                                                                                   | Description                                                                                                                |
| -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                                                      | :heavy_check_mark:                                                                                                         | The context to use for the request.                                                                                        |
| `request`                                                                                                                  | [shared.MyCredentialsServiceStartEnrollmentRequest](../../pkg/models/shared/mycredentialsservicestartenrollmentrequest.md) | :heavy_check_mark:                                                                                                         | The request object to use for the request.                                                                                 |
| `opts`                                                                                                                     | [][operations.Option](../../pkg/models/operations/option.md)                                                               | :heavy_minus_sign:                                                                                                         | The options for this request.                                                                                              |

### Response

**[*operations.C1APICredentialV1MyCredentialsServiceStartEnrollmentResponse](../../pkg/models/operations/c1apicredentialv1mycredentialsservicestartenrollmentresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## Update

Update changes an enrolled credential's display name using an update mask. Requires an interactive browser sign-in within the last five minutes; delegated credentials cannot update sign-in methods.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.credential.v1.MyCredentialsService.Update" method="patch" path="/api/v1/my-credentials/{credential_id}" -->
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

    res, err := s.MyCredentials.Update(ctx, operations.C1APICredentialV1MyCredentialsServiceUpdateRequest{
        CredentialID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.MyCredentialsServiceUpdateResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                          | Type                                                                                                                                               | Required                                                                                                                                           | Description                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                              | [context.Context](https://pkg.go.dev/context#Context)                                                                                              | :heavy_check_mark:                                                                                                                                 | The context to use for the request.                                                                                                                |
| `request`                                                                                                                                          | [operations.C1APICredentialV1MyCredentialsServiceUpdateRequest](../../pkg/models/operations/c1apicredentialv1mycredentialsserviceupdaterequest.md) | :heavy_check_mark:                                                                                                                                 | The request object to use for the request.                                                                                                         |
| `opts`                                                                                                                                             | [][operations.Option](../../pkg/models/operations/option.md)                                                                                       | :heavy_minus_sign:                                                                                                                                 | The options for this request.                                                                                                                      |

### Response

**[*operations.C1APICredentialV1MyCredentialsServiceUpdateResponse](../../pkg/models/operations/c1apicredentialv1mycredentialsserviceupdateresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |