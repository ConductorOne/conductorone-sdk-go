# Filter

Which items to list.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.FilterReviewItemFilterUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Filter("custom_value")
```


## Values

| Name                                | Value                               |
| ----------------------------------- | ----------------------------------- |
| `FilterReviewItemFilterUnspecified` | REVIEW_ITEM_FILTER_UNSPECIFIED      |
| `FilterReviewItemFilterNotReviewed` | REVIEW_ITEM_FILTER_NOT_REVIEWED     |
| `FilterReviewItemFilterSaved`       | REVIEW_ITEM_FILTER_SAVED            |
| `FilterReviewItemFilterAll`         | REVIEW_ITEM_FILTER_ALL              |