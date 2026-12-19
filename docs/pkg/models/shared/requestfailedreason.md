# RequestFailedReason

Why the request failed.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.RequestFailedReasonFailureReasonUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.RequestFailedReason("custom_value")
```


## Values

| Name                                                  | Value                                                 |
| ----------------------------------------------------- | ----------------------------------------------------- |
| `RequestFailedReasonFailureReasonUnspecified`         | FAILURE_REASON_UNSPECIFIED                            |
| `RequestFailedReasonFailureReasonInternal`            | FAILURE_REASON_INTERNAL                               |
| `RequestFailedReasonFailureReasonUpstreamUnavailable` | FAILURE_REASON_UPSTREAM_UNAVAILABLE                   |
| `RequestFailedReasonFailureReasonProvisioningFailed`  | FAILURE_REASON_PROVISIONING_FAILED                    |
| `RequestFailedReasonFailureReasonTimedOut`            | FAILURE_REASON_TIMED_OUT                              |