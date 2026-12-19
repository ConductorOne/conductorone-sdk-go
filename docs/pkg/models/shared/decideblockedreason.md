# DecideBlockedReason

Why.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.DecideBlockedReasonCannotDecideReasonUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.DecideBlockedReason("custom_value")
```


## Values

| Name                                                  | Value                                                 |
| ----------------------------------------------------- | ----------------------------------------------------- |
| `DecideBlockedReasonCannotDecideReasonUnspecified`    | CANNOT_DECIDE_REASON_UNSPECIFIED                      |
| `DecideBlockedReasonCannotDecideReasonSelfApproval`   | CANNOT_DECIDE_REASON_SELF_APPROVAL                    |
| `DecideBlockedReasonCannotDecideReasonAlreadyDecided` | CANNOT_DECIDE_REASON_ALREADY_DECIDED                  |
| `DecideBlockedReasonCannotDecideReasonNotCurrent`     | CANNOT_DECIDE_REASON_NOT_CURRENT                      |