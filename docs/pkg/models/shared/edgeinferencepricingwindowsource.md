# EdgeInferencePricingWindowSource

Provenance of this window.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EdgeInferencePricingWindowSourceEdgeInferencePricingSourceUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EdgeInferencePricingWindowSource("custom_value")
```


## Values

| Name                                                                       | Value                                                                      |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `EdgeInferencePricingWindowSourceEdgeInferencePricingSourceUnspecified`    | EDGE_INFERENCE_PRICING_SOURCE_UNSPECIFIED                                  |
| `EdgeInferencePricingWindowSourceEdgeInferencePricingSourceStaticBaseline` | EDGE_INFERENCE_PRICING_SOURCE_STATIC_BASELINE                              |
| `EdgeInferencePricingWindowSourceEdgeInferencePricingSourceDiscovered`     | EDGE_INFERENCE_PRICING_SOURCE_DISCOVERED                                   |
| `EdgeInferencePricingWindowSourceEdgeInferencePricingSourceModelsDev`      | EDGE_INFERENCE_PRICING_SOURCE_MODELS_DEV                                   |
| `EdgeInferencePricingWindowSourceEdgeInferencePricingSourceAwsBedrock`     | EDGE_INFERENCE_PRICING_SOURCE_AWS_BEDROCK                                  |
| `EdgeInferencePricingWindowSourceEdgeInferencePricingSourceCustomOverride` | EDGE_INFERENCE_PRICING_SOURCE_CUSTOM_OVERRIDE                              |