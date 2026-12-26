# TaskRecommendation

The recommendation field.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.TaskRecommendationInsightRecommendationUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.TaskRecommendation("custom_value")
```


## Values

| Name                                                 | Value                                                |
| ---------------------------------------------------- | ---------------------------------------------------- |
| `TaskRecommendationInsightRecommendationUnspecified` | INSIGHT_RECOMMENDATION_UNSPECIFIED                   |
| `TaskRecommendationInsightRecommendationApprove`     | INSIGHT_RECOMMENDATION_APPROVE                       |
| `TaskRecommendationInsightRecommendationDeny`        | INSIGHT_RECOMMENDATION_DENY                          |
| `TaskRecommendationInsightRecommendationReview`      | INSIGHT_RECOMMENDATION_REVIEW                        |