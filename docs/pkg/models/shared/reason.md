# Reason

Why the change was rejected.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ReasonRejectionReasonUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Reason("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `ReasonRejectionReasonUnspecified`           | REJECTION_REASON_UNSPECIFIED                 |
| `ReasonRejectionReasonStale`                 | REJECTION_REASON_STALE                       |
| `ReasonRejectionReasonNotAllowed`            | REJECTION_REASON_NOT_ALLOWED                 |
| `ReasonRejectionReasonNotEligible`           | REJECTION_REASON_NOT_ELIGIBLE                |
| `ReasonRejectionReasonItemUnavailable`       | REJECTION_REASON_ITEM_UNAVAILABLE            |
| `ReasonRejectionReasonDurationNotAllowed`    | REJECTION_REASON_DURATION_NOT_ALLOWED        |
| `ReasonRejectionReasonJustificationRequired` | REJECTION_REASON_JUSTIFICATION_REQUIRED      |
| `ReasonRejectionReasonAccountRequired`       | REJECTION_REASON_ACCOUNT_REQUIRED            |
| `ReasonRejectionReasonInvalidForm`           | REJECTION_REASON_INVALID_FORM                |
| `ReasonRejectionReasonCommentRequired`       | REJECTION_REASON_COMMENT_REQUIRED            |
| `ReasonRejectionReasonReasonRequired`        | REJECTION_REASON_REASON_REQUIRED             |
| `ReasonRejectionReasonLimitExceeded`         | REJECTION_REASON_LIMIT_EXCEEDED              |
| `ReasonRejectionReasonWithdrawNotAllowed`    | REJECTION_REASON_WITHDRAW_NOT_ALLOWED        |
| `ReasonRejectionReasonNotRevocable`          | REJECTION_REASON_NOT_REVOCABLE               |
| `ReasonRejectionReasonAlreadyHasAccess`      | REJECTION_REASON_ALREADY_HAS_ACCESS          |