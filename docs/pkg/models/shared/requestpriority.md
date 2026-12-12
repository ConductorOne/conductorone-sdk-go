# RequestPriority

Request tier for Gemini publisher models on a Vertex Chat route target. Omit to keep Google's default behavior.
 Provider connections do not accept a tier.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.RequestPriorityEdgeInferenceVertexRequestPriorityUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.RequestPriority("custom_value")
```


## Values

| Name                                                               | Value                                                              |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `RequestPriorityEdgeInferenceVertexRequestPriorityUnspecified`     | EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_UNSPECIFIED                 |
| `RequestPriorityEdgeInferenceVertexRequestPriorityPriority`        | EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_PRIORITY                    |
| `RequestPriorityEdgeInferenceVertexRequestPriorityFlex`            | EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_FLEX                        |
| `RequestPriorityEdgeInferenceVertexRequestPriorityProvisionedOnly` | EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_PROVISIONED_ONLY            |
| `RequestPriorityEdgeInferenceVertexRequestPrioritySharedOnly`      | EDGE_INFERENCE_VERTEX_REQUEST_PRIORITY_SHARED_ONLY                 |