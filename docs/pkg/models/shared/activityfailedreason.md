# ActivityFailedReason

Why the request failed.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ActivityFailedReasonFailureReasonUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ActivityFailedReason("custom_value")
```


## Values

| Name                                                   | Value                                                  |
| ------------------------------------------------------ | ------------------------------------------------------ |
| `ActivityFailedReasonFailureReasonUnspecified`         | FAILURE_REASON_UNSPECIFIED                             |
| `ActivityFailedReasonFailureReasonInternal`            | FAILURE_REASON_INTERNAL                                |
| `ActivityFailedReasonFailureReasonUpstreamUnavailable` | FAILURE_REASON_UPSTREAM_UNAVAILABLE                    |
| `ActivityFailedReasonFailureReasonProvisioningFailed`  | FAILURE_REASON_PROVISIONING_FAILED                     |
| `ActivityFailedReasonFailureReasonTimedOut`            | FAILURE_REASON_TIMED_OUT                               |