# HarnessKind

The coding-agent harness that intercepted the call.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.HarnessKindLocalMcpHarnessKindUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.HarnessKind("custom_value")
```


## Values

| Name                                        | Value                                       |
| ------------------------------------------- | ------------------------------------------- |
| `HarnessKindLocalMcpHarnessKindUnspecified` | LOCAL_MCP_HARNESS_KIND_UNSPECIFIED          |
| `HarnessKindLocalMcpHarnessKindClaudeCode`  | LOCAL_MCP_HARNESS_KIND_CLAUDE_CODE          |
| `HarnessKindLocalMcpHarnessKindCodex`       | LOCAL_MCP_HARNESS_KIND_CODEX                |