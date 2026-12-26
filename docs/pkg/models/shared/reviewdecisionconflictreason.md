# ReviewDecisionConflictReason

Why the item conflicted.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ReviewDecisionConflictReasonConflictReasonUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ReviewDecisionConflictReason("custom_value")
```


## Values

| Name                                                    | Value                                                   |
| ------------------------------------------------------- | ------------------------------------------------------- |
| `ReviewDecisionConflictReasonConflictReasonUnspecified` | CONFLICT_REASON_UNSPECIFIED                             |
| `ReviewDecisionConflictReasonConflictReasonReassigned`  | CONFLICT_REASON_REASSIGNED                              |
| `ReviewDecisionConflictReasonConflictReasonClosed`      | CONFLICT_REASON_CLOSED                                  |
| `ReviewDecisionConflictReasonConflictReasonChanged`     | CONFLICT_REASON_CHANGED                                 |