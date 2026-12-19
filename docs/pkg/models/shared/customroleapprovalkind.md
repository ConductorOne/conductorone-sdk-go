# CustomRoleApprovalKind

The operation the approval authorized.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.CustomRoleApprovalKindCustomRoleApprovalKindUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.CustomRoleApprovalKind("custom_value")
```


## Values

| Name                                                         | Value                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| `CustomRoleApprovalKindCustomRoleApprovalKindUnspecified`    | CUSTOM_ROLE_APPROVAL_KIND_UNSPECIFIED                        |
| `CustomRoleApprovalKindCustomRoleApprovalKindPublish`        | CUSTOM_ROLE_APPROVAL_KIND_PUBLISH                            |
| `CustomRoleApprovalKindCustomRoleApprovalKindRetire`         | CUSTOM_ROLE_APPROVAL_KIND_RETIRE                             |
| `CustomRoleApprovalKindCustomRoleApprovalKindRemoveBindings` | CUSTOM_ROLE_APPROVAL_KIND_REMOVE_BINDINGS                    |