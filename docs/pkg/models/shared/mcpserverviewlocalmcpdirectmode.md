# MCPServerViewLocalMCPDirectMode

Override for direct calls from local agent harnesses. Unspecified inherits the tenant setting.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.MCPServerViewLocalMCPDirectModeLocalMcpDirectModeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.MCPServerViewLocalMCPDirectMode("custom_value")
```


## Values

| Name                                                               | Value                                                              |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `MCPServerViewLocalMCPDirectModeLocalMcpDirectModeUnspecified`     | LOCAL_MCP_DIRECT_MODE_UNSPECIFIED                                  |
| `MCPServerViewLocalMCPDirectModeLocalMcpDirectModeGatewayRequired` | LOCAL_MCP_DIRECT_MODE_GATEWAY_REQUIRED                             |
| `MCPServerViewLocalMCPDirectModeLocalMcpDirectModeDirectWithHooks` | LOCAL_MCP_DIRECT_MODE_DIRECT_WITH_HOOKS                            |
| `MCPServerViewLocalMCPDirectModeLocalMcpDirectModeBlocked`         | LOCAL_MCP_DIRECT_MODE_BLOCKED                                      |