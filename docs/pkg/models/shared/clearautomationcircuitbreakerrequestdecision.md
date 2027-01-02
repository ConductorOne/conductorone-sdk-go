# ClearAutomationCircuitBreakerRequestDecision

What to do with paused executions. UNSPECIFIED means clear the breaker
 only (backward-compatible default). RUN or CANCEL creates a bulk action
 to resolve them asynchronously.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ClearAutomationCircuitBreakerRequestDecisionPausedExecutionDecisionUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ClearAutomationCircuitBreakerRequestDecision("custom_value")
```


## Values

| Name                                                                             | Value                                                                            |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ClearAutomationCircuitBreakerRequestDecisionPausedExecutionDecisionUnspecified` | PAUSED_EXECUTION_DECISION_UNSPECIFIED                                            |
| `ClearAutomationCircuitBreakerRequestDecisionPausedExecutionDecisionRun`         | PAUSED_EXECUTION_DECISION_RUN                                                    |
| `ClearAutomationCircuitBreakerRequestDecisionPausedExecutionDecisionCancel`      | PAUSED_EXECUTION_DECISION_CANCEL                                                 |