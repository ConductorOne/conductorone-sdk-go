# CheckToolCallResponseDecision

The decision field.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.CheckToolCallResponseDecisionLocalMcpDecisionUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.CheckToolCallResponseDecision("custom_value")
```


## Values

| Name                                                             | Value                                                            |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `CheckToolCallResponseDecisionLocalMcpDecisionUnspecified`       | LOCAL_MCP_DECISION_UNSPECIFIED                                   |
| `CheckToolCallResponseDecisionLocalMcpDecisionAllow`             | LOCAL_MCP_DECISION_ALLOW                                         |
| `CheckToolCallResponseDecisionLocalMcpDecisionDeny`              | LOCAL_MCP_DECISION_DENY                                          |
| `CheckToolCallResponseDecisionLocalMcpDecisionUseGateway`        | LOCAL_MCP_DECISION_USE_GATEWAY                                   |
| `CheckToolCallResponseDecisionLocalMcpDecisionApprovalRequired`  | LOCAL_MCP_DECISION_APPROVAL_REQUIRED                             |
| `CheckToolCallResponseDecisionLocalMcpDecisionAccessRequestable` | LOCAL_MCP_DECISION_ACCESS_REQUESTABLE                            |