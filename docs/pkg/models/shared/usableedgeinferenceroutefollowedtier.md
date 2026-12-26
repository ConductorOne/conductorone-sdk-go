# UsableEdgeInferenceRouteFollowedTier

C1 tier this route follows; UNSPECIFIED when it follows none.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.UsableEdgeInferenceRouteFollowedTierEdgeInferenceTierUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.UsableEdgeInferenceRouteFollowedTier("custom_value")
```


## Values

| Name                                                               | Value                                                              |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `UsableEdgeInferenceRouteFollowedTierEdgeInferenceTierUnspecified` | EDGE_INFERENCE_TIER_UNSPECIFIED                                    |
| `UsableEdgeInferenceRouteFollowedTierEdgeInferenceTierFast`        | EDGE_INFERENCE_TIER_FAST                                           |
| `UsableEdgeInferenceRouteFollowedTierEdgeInferenceTierBalanced`    | EDGE_INFERENCE_TIER_BALANCED                                       |
| `UsableEdgeInferenceRouteFollowedTierEdgeInferenceTierBest`        | EDGE_INFERENCE_TIER_BEST                                           |