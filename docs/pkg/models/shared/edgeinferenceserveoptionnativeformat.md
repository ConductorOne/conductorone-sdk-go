# EdgeInferenceServeOptionNativeFormat

Client format the option serves.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EdgeInferenceServeOptionNativeFormatEdgeInferenceNativeFormatUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EdgeInferenceServeOptionNativeFormat("custom_value")
```


## Values

| Name                                                                             | Value                                                                            |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `EdgeInferenceServeOptionNativeFormatEdgeInferenceNativeFormatUnspecified`       | EDGE_INFERENCE_NATIVE_FORMAT_UNSPECIFIED                                         |
| `EdgeInferenceServeOptionNativeFormatEdgeInferenceNativeFormatOpenaiResponses`   | EDGE_INFERENCE_NATIVE_FORMAT_OPENAI_RESPONSES                                    |
| `EdgeInferenceServeOptionNativeFormatEdgeInferenceNativeFormatOpenaiChat`        | EDGE_INFERENCE_NATIVE_FORMAT_OPENAI_CHAT                                         |
| `EdgeInferenceServeOptionNativeFormatEdgeInferenceNativeFormatAnthropicMessages` | EDGE_INFERENCE_NATIVE_FORMAT_ANTHROPIC_MESSAGES                                  |
| `EdgeInferenceServeOptionNativeFormatEdgeInferenceNativeFormatOpenaiDecisions`   | EDGE_INFERENCE_NATIVE_FORMAT_OPENAI_DECISIONS                                    |
| `EdgeInferenceServeOptionNativeFormatEdgeInferenceNativeFormatTypesafeSystemone` | EDGE_INFERENCE_NATIVE_FORMAT_TYPESAFE_SYSTEMONE                                  |
| `EdgeInferenceServeOptionNativeFormatEdgeInferenceNativeFormatGeminiDecisions`   | EDGE_INFERENCE_NATIVE_FORMAT_GEMINI_DECISIONS                                    |