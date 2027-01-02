# CustomRoleFindingActionKind

The kind of remedy.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.CustomRoleFindingActionKindFindingActionKindUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.CustomRoleFindingActionKind("custom_value")
```


## Values

| Name                                                      | Value                                                     |
| --------------------------------------------------------- | --------------------------------------------------------- |
| `CustomRoleFindingActionKindFindingActionKindUnspecified` | FINDING_ACTION_KIND_UNSPECIFIED                           |
| `CustomRoleFindingActionKindFindingActionKindFix`         | FINDING_ACTION_KIND_FIX                                   |
| `CustomRoleFindingActionKindFindingActionKindAcknowledge` | FINDING_ACTION_KIND_ACKNOWLEDGE                           |
| `CustomRoleFindingActionKindFindingActionKindExplain`     | FINDING_ACTION_KIND_EXPLAIN                               |