# Recommendation

The decision ConductorOne recommends. Set only for an approval step while it is current and assigned to the caller.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.RecommendationRecommendationUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Recommendation("custom_value")
```


## Values

| Name                                      | Value                                     |
| ----------------------------------------- | ----------------------------------------- |
| `RecommendationRecommendationUnspecified` | RECOMMENDATION_UNSPECIFIED                |
| `RecommendationRecommendationApprove`     | RECOMMENDATION_APPROVE                    |
| `RecommendationRecommendationDeny`        | RECOMMENDATION_DENY                       |
| `RecommendationRecommendationReview`      | RECOMMENDATION_REVIEW                     |