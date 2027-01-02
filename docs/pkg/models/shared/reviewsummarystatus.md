# ReviewSummaryStatus

The review's state for the caller, derived from the caller's progress and submissions.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ReviewSummaryStatusReviewStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ReviewSummaryStatus("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `ReviewSummaryStatusReviewStatusUnspecified` | REVIEW_STATUS_UNSPECIFIED                    |
| `ReviewSummaryStatusReviewStatusNotStarted`  | REVIEW_STATUS_NOT_STARTED                    |
| `ReviewSummaryStatusReviewStatusInProgress`  | REVIEW_STATUS_IN_PROGRESS                    |
| `ReviewSummaryStatusReviewStatusReady`       | REVIEW_STATUS_READY                          |
| `ReviewSummaryStatusReviewStatusSubmitted`   | REVIEW_STATUS_SUBMITTED                      |
| `ReviewSummaryStatusReviewStatusProcessing`  | REVIEW_STATUS_PROCESSING                     |
| `ReviewSummaryStatusReviewStatusComplete`    | REVIEW_STATUS_COMPLETE                       |
| `ReviewSummaryStatusReviewStatusPartial`     | REVIEW_STATUS_PARTIAL                        |