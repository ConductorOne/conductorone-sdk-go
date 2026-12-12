# ReviewSubmissionState

The submission's current state, including waiting for signature, locking and processing.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ReviewSubmissionStateReviewSubmissionStateUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ReviewSubmissionState("custom_value")
```


## Values

| Name                                                            | Value                                                           |
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| `ReviewSubmissionStateReviewSubmissionStateUnspecified`         | REVIEW_SUBMISSION_STATE_UNSPECIFIED                             |
| `ReviewSubmissionStateReviewSubmissionStateWaitingForSignature` | REVIEW_SUBMISSION_STATE_WAITING_FOR_SIGNATURE                   |
| `ReviewSubmissionStateReviewSubmissionStatePending`             | REVIEW_SUBMISSION_STATE_PENDING                                 |
| `ReviewSubmissionStateReviewSubmissionStateProcessing`          | REVIEW_SUBMISSION_STATE_PROCESSING                              |
| `ReviewSubmissionStateReviewSubmissionStateCompleted`           | REVIEW_SUBMISSION_STATE_COMPLETED                               |
| `ReviewSubmissionStateReviewSubmissionStatePartial`             | REVIEW_SUBMISSION_STATE_PARTIAL                                 |
| `ReviewSubmissionStateReviewSubmissionStateError`               | REVIEW_SUBMISSION_STATE_ERROR                                   |
| `ReviewSubmissionStateReviewSubmissionStateLocking`             | REVIEW_SUBMISSION_STATE_LOCKING                                 |