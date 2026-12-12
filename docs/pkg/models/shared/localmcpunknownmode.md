# LocalMcpUnknownMode

Behavior for local agent harnesses calling unregistered MCP servers. Unspecified observes calls.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.LocalMcpUnknownModeLocalMcpUnknownModeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.LocalMcpUnknownMode("custom_value")
```


## Values

| Name                                                | Value                                               |
| --------------------------------------------------- | --------------------------------------------------- |
| `LocalMcpUnknownModeLocalMcpUnknownModeUnspecified` | LOCAL_MCP_UNKNOWN_MODE_UNSPECIFIED                  |
| `LocalMcpUnknownModeLocalMcpUnknownModeObserve`     | LOCAL_MCP_UNKNOWN_MODE_OBSERVE                      |
| `LocalMcpUnknownModeLocalMcpUnknownModeBlocked`     | LOCAL_MCP_UNKNOWN_MODE_BLOCKED                      |