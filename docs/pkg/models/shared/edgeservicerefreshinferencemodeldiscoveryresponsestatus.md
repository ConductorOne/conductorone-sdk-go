# EdgeServiceRefreshInferenceModelDiscoveryResponseStatus

Whether a refresh started or was skipped.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EdgeServiceRefreshInferenceModelDiscoveryResponseStatusEdgeInferenceModelDiscoveryStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EdgeServiceRefreshInferenceModelDiscoveryResponseStatus("custom_value")
```


## Values

| Name                                                                                                     | Value                                                                                                    |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `EdgeServiceRefreshInferenceModelDiscoveryResponseStatusEdgeInferenceModelDiscoveryStatusUnspecified`    | EDGE_INFERENCE_MODEL_DISCOVERY_STATUS_UNSPECIFIED                                                        |
| `EdgeServiceRefreshInferenceModelDiscoveryResponseStatusEdgeInferenceModelDiscoveryStatusStarted`        | EDGE_INFERENCE_MODEL_DISCOVERY_STATUS_STARTED                                                            |
| `EdgeServiceRefreshInferenceModelDiscoveryResponseStatusEdgeInferenceModelDiscoveryStatusAlreadyRunning` | EDGE_INFERENCE_MODEL_DISCOVERY_STATUS_ALREADY_RUNNING                                                    |
| `EdgeServiceRefreshInferenceModelDiscoveryResponseStatusEdgeInferenceModelDiscoveryStatusNotApplicable`  | EDGE_INFERENCE_MODEL_DISCOVERY_STATUS_NOT_APPLICABLE                                                     |
| `EdgeServiceRefreshInferenceModelDiscoveryResponseStatusEdgeInferenceModelDiscoveryStatusCooldown`       | EDGE_INFERENCE_MODEL_DISCOVERY_STATUS_COOLDOWN                                                           |