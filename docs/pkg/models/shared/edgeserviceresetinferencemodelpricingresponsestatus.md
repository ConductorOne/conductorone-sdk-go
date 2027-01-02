# EdgeServiceResetInferenceModelPricingResponseStatus

Whether the pricing sync was requested.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EdgeServiceResetInferenceModelPricingResponseStatusEdgeInferencePricingSyncStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EdgeServiceResetInferenceModelPricingResponseStatus("custom_value")
```


## Values

| Name                                                                                              | Value                                                                                             |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `EdgeServiceResetInferenceModelPricingResponseStatusEdgeInferencePricingSyncStatusUnspecified`    | EDGE_INFERENCE_PRICING_SYNC_STATUS_UNSPECIFIED                                                    |
| `EdgeServiceResetInferenceModelPricingResponseStatusEdgeInferencePricingSyncStatusStarted`        | EDGE_INFERENCE_PRICING_SYNC_STATUS_STARTED                                                        |
| `EdgeServiceResetInferenceModelPricingResponseStatusEdgeInferencePricingSyncStatusAlreadyRunning` | EDGE_INFERENCE_PRICING_SYNC_STATUS_ALREADY_RUNNING                                                |
| `EdgeServiceResetInferenceModelPricingResponseStatusEdgeInferencePricingSyncStatusUnavailable`    | EDGE_INFERENCE_PRICING_SYNC_STATUS_UNAVAILABLE                                                    |