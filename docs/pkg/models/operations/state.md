# State

Only custom roles whose selected version is in this state.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/operations"
)

value := operations.StateCustomRoleVersionStateUnspecified

// Open enum: custom values can be created with a direct type cast
custom := operations.State("custom_value")
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `StateCustomRoleVersionStateUnspecified` | CUSTOM_ROLE_VERSION_STATE_UNSPECIFIED    |
| `StateCustomRoleVersionStateDraft`       | CUSTOM_ROLE_VERSION_STATE_DRAFT          |
| `StateCustomRoleVersionStatePublished`   | CUSTOM_ROLE_VERSION_STATE_PUBLISHED      |
| `StateCustomRoleVersionStateRetired`     | CUSTOM_ROLE_VERSION_STATE_RETIRED        |
| `StateCustomRoleVersionStateSuperseded`  | CUSTOM_ROLE_VERSION_STATE_SUPERSEDED     |