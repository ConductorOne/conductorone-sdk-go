# RequestSummaryStatus

The request's status.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.RequestSummaryStatusRequestStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.RequestSummaryStatus("custom_value")
```


## Values

| Name                                                | Value                                               |
| --------------------------------------------------- | --------------------------------------------------- |
| `RequestSummaryStatusRequestStatusUnspecified`      | REQUEST_STATUS_UNSPECIFIED                          |
| `RequestSummaryStatusRequestStatusSubmitted`        | REQUEST_STATUS_SUBMITTED                            |
| `RequestSummaryStatusRequestStatusNeedsInformation` | REQUEST_STATUS_NEEDS_INFORMATION                    |
| `RequestSummaryStatusRequestStatusPendingApproval`  | REQUEST_STATUS_PENDING_APPROVAL                     |
| `RequestSummaryStatusRequestStatusProvisioning`     | REQUEST_STATUS_PROVISIONING                         |
| `RequestSummaryStatusRequestStatusGranted`          | REQUEST_STATUS_GRANTED                              |
| `RequestSummaryStatusRequestStatusNotConfirmed`     | REQUEST_STATUS_NOT_CONFIRMED                        |
| `RequestSummaryStatusRequestStatusDenied`           | REQUEST_STATUS_DENIED                               |
| `RequestSummaryStatusRequestStatusWithdrawn`        | REQUEST_STATUS_WITHDRAWN                            |
| `RequestSummaryStatusRequestStatusExpired`          | REQUEST_STATUS_EXPIRED                              |
| `RequestSummaryStatusRequestStatusFailed`           | REQUEST_STATUS_FAILED                               |
| `RequestSummaryStatusRequestStatusRevokePending`    | REQUEST_STATUS_REVOKE_PENDING                       |
| `RequestSummaryStatusRequestStatusRevoked`          | REQUEST_STATUS_REVOKED                              |
| `RequestSummaryStatusRequestStatusAwaitingAssignee` | REQUEST_STATUS_AWAITING_ASSIGNEE                    |