# CustomRoleVersionState

The lifecycle state of this version.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.CustomRoleVersionStateCustomRoleVersionStateUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.CustomRoleVersionState("custom_value")
```


## Values

| Name                                                      | Value                                                     |
| --------------------------------------------------------- | --------------------------------------------------------- |
| `CustomRoleVersionStateCustomRoleVersionStateUnspecified` | CUSTOM_ROLE_VERSION_STATE_UNSPECIFIED                     |
| `CustomRoleVersionStateCustomRoleVersionStateDraft`       | CUSTOM_ROLE_VERSION_STATE_DRAFT                           |
| `CustomRoleVersionStateCustomRoleVersionStatePublished`   | CUSTOM_ROLE_VERSION_STATE_PUBLISHED                       |
| `CustomRoleVersionStateCustomRoleVersionStateRetired`     | CUSTOM_ROLE_VERSION_STATE_RETIRED                         |
| `CustomRoleVersionStateCustomRoleVersionStateSuperseded`  | CUSTOM_ROLE_VERSION_STATE_SUPERSEDED                      |