# SubmittedFailedReason

Why the decision failed.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.SubmittedFailedReasonFailureReasonUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.SubmittedFailedReason("custom_value")
```


## Values

| Name                                                    | Value                                                   |
| ------------------------------------------------------- | ------------------------------------------------------- |
| `SubmittedFailedReasonFailureReasonUnspecified`         | FAILURE_REASON_UNSPECIFIED                              |
| `SubmittedFailedReasonFailureReasonInternal`            | FAILURE_REASON_INTERNAL                                 |
| `SubmittedFailedReasonFailureReasonUpstreamUnavailable` | FAILURE_REASON_UPSTREAM_UNAVAILABLE                     |
| `SubmittedFailedReasonFailureReasonProvisioningFailed`  | FAILURE_REASON_PROVISIONING_FAILED                      |
| `SubmittedFailedReasonFailureReasonTimedOut`            | FAILURE_REASON_TIMED_OUT                                |