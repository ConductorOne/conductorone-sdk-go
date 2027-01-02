# WithdrawBlockedReason

Why withdrawal is blocked. Unspecified when the reason is not known.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.WithdrawBlockedReasonWithdrawBlockedReasonUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.WithdrawBlockedReason("custom_value")
```


## Values

| Name                                                            | Value                                                           |
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| `WithdrawBlockedReasonWithdrawBlockedReasonUnspecified`         | WITHDRAW_BLOCKED_REASON_UNSPECIFIED                             |
| `WithdrawBlockedReasonWithdrawBlockedReasonProvisioningStarted` | WITHDRAW_BLOCKED_REASON_PROVISIONING_STARTED                    |