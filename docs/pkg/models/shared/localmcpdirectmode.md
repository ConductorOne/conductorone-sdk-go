# LocalMcpDirectMode

Default for local agent harnesses calling registered MCP sources. Unspecified requires the C1 gateway.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.LocalMcpDirectModeLocalMcpDirectModeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.LocalMcpDirectMode("custom_value")
```


## Values

| Name                                                  | Value                                                 |
| ----------------------------------------------------- | ----------------------------------------------------- |
| `LocalMcpDirectModeLocalMcpDirectModeUnspecified`     | LOCAL_MCP_DIRECT_MODE_UNSPECIFIED                     |
| `LocalMcpDirectModeLocalMcpDirectModeGatewayRequired` | LOCAL_MCP_DIRECT_MODE_GATEWAY_REQUIRED                |
| `LocalMcpDirectModeLocalMcpDirectModeDirectWithHooks` | LOCAL_MCP_DIRECT_MODE_DIRECT_WITH_HOOKS               |
| `LocalMcpDirectModeLocalMcpDirectModeBlocked`         | LOCAL_MCP_DIRECT_MODE_BLOCKED                         |