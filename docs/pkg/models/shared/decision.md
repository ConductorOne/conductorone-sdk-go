# Decision

The decision.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.DecisionDecisionUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Decision("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `DecisionDecisionUnspecified` | DECISION_UNSPECIFIED          |
| `DecisionDecisionApprove`     | DECISION_APPROVE              |
| `DecisionDecisionDeny`        | DECISION_DENY                 |