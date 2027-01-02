# SetBy

Who supplies the value. Defaults to the admin.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.SetByMcpServerCustomHeaderSetByUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.SetBy("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `SetByMcpServerCustomHeaderSetByUnspecified` | MCP_SERVER_CUSTOM_HEADER_SET_BY_UNSPECIFIED  |
| `SetByMcpServerCustomHeaderSetByAdmin`       | MCP_SERVER_CUSTOM_HEADER_SET_BY_ADMIN        |
| `SetByMcpServerCustomHeaderSetByUser`        | MCP_SERVER_CUSTOM_HEADER_SET_BY_USER         |