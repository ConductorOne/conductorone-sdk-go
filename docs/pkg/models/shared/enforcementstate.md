# EnforcementState

Whether the published version of the custom role is enforced, whichever version this view selects.
 Unspecified when no version is published, and in lists: it is set on get and on the responses of create, update, publish and retire.
 The findings of the published version, from Analyze, say why a role is fenced.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EnforcementStateCustomRoleEnforcementStateUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EnforcementState("custom_value")
```


## Values

| Name                                                    | Value                                                   |
| ------------------------------------------------------- | ------------------------------------------------------- |
| `EnforcementStateCustomRoleEnforcementStateUnspecified` | CUSTOM_ROLE_ENFORCEMENT_STATE_UNSPECIFIED               |
| `EnforcementStateCustomRoleEnforcementStateActive`      | CUSTOM_ROLE_ENFORCEMENT_STATE_ACTIVE                    |
| `EnforcementStateCustomRoleEnforcementStateFenced`      | CUSTOM_ROLE_ENFORCEMENT_STATE_FENCED                    |
| `EnforcementStateCustomRoleEnforcementStateStale`       | CUSTOM_ROLE_ENFORCEMENT_STATE_STALE                     |