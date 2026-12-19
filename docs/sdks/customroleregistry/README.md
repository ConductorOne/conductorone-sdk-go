# CustomRoleRegistry

## Overview

### Available Operations

* [GetJSONSchema](#getjsonschema) - Get Json Schema
* [ListActions](#listactions) - List Actions
* [ListConditions](#listconditions) - List Conditions
* [ListResourceTypes](#listresourcetypes) - List Resource Types

## GetJSONSchema

Get the JSON Schema for custom role definitions.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleRegistryService.GetJsonSchema" method="get" path="/api/v1/iam/custom-role-registry/json-schema" -->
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

    res, err := s.CustomRoleRegistry.GetJSONSchema(ctx)
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleRegistryServiceGetJSONSchemaResponse != nil {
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

**[*operations.C1APICustomRoleV1CustomRoleRegistryServiceGetJSONSchemaResponse](../../pkg/models/operations/c1apicustomrolev1customroleregistryservicegetjsonschemaresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListActions

List action catalog entries, optionally for one resource type.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleRegistryService.ListActions" method="get" path="/api/v1/iam/custom-role-registry/actions" -->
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

    res, err := s.CustomRoleRegistry.ListActions(ctx, operations.C1APICustomRoleV1CustomRoleRegistryServiceListActionsRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleRegistryServiceListActionsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                              | Type                                                                                                                                                                   | Required                                                                                                                                                               | Description                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                                                                                                  | :heavy_check_mark:                                                                                                                                                     | The context to use for the request.                                                                                                                                    |
| `request`                                                                                                                                                              | [operations.C1APICustomRoleV1CustomRoleRegistryServiceListActionsRequest](../../pkg/models/operations/c1apicustomrolev1customroleregistryservicelistactionsrequest.md) | :heavy_check_mark:                                                                                                                                                     | The request object to use for the request.                                                                                                                             |
| `opts`                                                                                                                                                                 | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                           | :heavy_minus_sign:                                                                                                                                                     | The options for this request.                                                                                                                                          |

### Response

**[*operations.C1APICustomRoleV1CustomRoleRegistryServiceListActionsResponse](../../pkg/models/operations/c1apicustomrolev1customroleregistryservicelistactionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListConditions

List condition registry entries, optionally those admitted for one resource type.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleRegistryService.ListConditions" method="get" path="/api/v1/iam/custom-role-registry/conditions" -->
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

    res, err := s.CustomRoleRegistry.ListConditions(ctx, operations.C1APICustomRoleV1CustomRoleRegistryServiceListConditionsRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleRegistryServiceListConditionsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                                                                                    | Type                                                                                                                                                                         | Required                                                                                                                                                                     | Description                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                                                                        | [context.Context](https://pkg.go.dev/context#Context)                                                                                                                        | :heavy_check_mark:                                                                                                                                                           | The context to use for the request.                                                                                                                                          |
| `request`                                                                                                                                                                    | [operations.C1APICustomRoleV1CustomRoleRegistryServiceListConditionsRequest](../../pkg/models/operations/c1apicustomrolev1customroleregistryservicelistconditionsrequest.md) | :heavy_check_mark:                                                                                                                                                           | The request object to use for the request.                                                                                                                                   |
| `opts`                                                                                                                                                                       | [][operations.Option](../../pkg/models/operations/option.md)                                                                                                                 | :heavy_minus_sign:                                                                                                                                                           | The options for this request.                                                                                                                                                |

### Response

**[*operations.C1APICustomRoleV1CustomRoleRegistryServiceListConditionsResponse](../../pkg/models/operations/c1apicustomrolev1customroleregistryservicelistconditionsresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |

## ListResourceTypes

List the resource types that have action catalog entries.

### Example Usage

<!-- UsageSnippet language="go" operationID="c1.api.custom_role.v1.CustomRoleRegistryService.ListResourceTypes" method="get" path="/api/v1/iam/custom-role-registry/resource-types" -->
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

    res, err := s.CustomRoleRegistry.ListResourceTypes(ctx)
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomRoleRegistryServiceListResourceTypesResponse != nil {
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

**[*operations.C1APICustomRoleV1CustomRoleRegistryServiceListResourceTypesResponse](../../pkg/models/operations/c1apicustomrolev1customroleregistryservicelistresourcetypesresponse.md), error**

### Errors

| Error Type         | Status Code        | Content Type       |
| ------------------ | ------------------ | ------------------ |
| sdkerrors.SDKError | 4XX, 5XX           | \*/\*              |