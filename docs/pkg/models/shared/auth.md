# Auth

Authentication used for requests to this endpoint.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.AuthEdgeInferenceCustomAuthUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Auth("custom_value")
```


## Values

| Name                                     | Value                                    |
| ---------------------------------------- | ---------------------------------------- |
| `AuthEdgeInferenceCustomAuthUnspecified` | EDGE_INFERENCE_CUSTOM_AUTH_UNSPECIFIED   |
| `AuthEdgeInferenceCustomAuthBearer`      | EDGE_INFERENCE_CUSTOM_AUTH_BEARER        |
| `AuthEdgeInferenceCustomAuthNone`        | EDGE_INFERENCE_CUSTOM_AUTH_NONE          |