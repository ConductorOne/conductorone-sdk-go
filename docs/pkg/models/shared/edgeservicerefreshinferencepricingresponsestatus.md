# EdgeServiceRefreshInferencePricingResponseStatus

Whether the pricing sync was requested.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EdgeServiceRefreshInferencePricingResponseStatusEdgeInferencePricingSyncStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EdgeServiceRefreshInferencePricingResponseStatus("custom_value")
```


## Values

| Name                                                                                           | Value                                                                                          |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `EdgeServiceRefreshInferencePricingResponseStatusEdgeInferencePricingSyncStatusUnspecified`    | EDGE_INFERENCE_PRICING_SYNC_STATUS_UNSPECIFIED                                                 |
| `EdgeServiceRefreshInferencePricingResponseStatusEdgeInferencePricingSyncStatusStarted`        | EDGE_INFERENCE_PRICING_SYNC_STATUS_STARTED                                                     |
| `EdgeServiceRefreshInferencePricingResponseStatusEdgeInferencePricingSyncStatusAlreadyRunning` | EDGE_INFERENCE_PRICING_SYNC_STATUS_ALREADY_RUNNING                                             |
| `EdgeServiceRefreshInferencePricingResponseStatusEdgeInferencePricingSyncStatusUnavailable`    | EDGE_INFERENCE_PRICING_SYNC_STATUS_UNAVAILABLE                                                 |