# ReportToolCallResultRequestOutcome

The outcome field.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ReportToolCallResultRequestOutcomeLocalMcpReportOutcomeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ReportToolCallResultRequestOutcome("custom_value")
```


## Values

| Name                                                                 | Value                                                                |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `ReportToolCallResultRequestOutcomeLocalMcpReportOutcomeUnspecified` | LOCAL_MCP_REPORT_OUTCOME_UNSPECIFIED                                 |
| `ReportToolCallResultRequestOutcomeLocalMcpReportOutcomeContinued`   | LOCAL_MCP_REPORT_OUTCOME_CONTINUED                                   |
| `ReportToolCallResultRequestOutcomeLocalMcpReportOutcomeBlocked`     | LOCAL_MCP_REPORT_OUTCOME_BLOCKED                                     |
| `ReportToolCallResultRequestOutcomeLocalMcpReportOutcomeSucceeded`   | LOCAL_MCP_REPORT_OUTCOME_SUCCEEDED                                   |
| `ReportToolCallResultRequestOutcomeLocalMcpReportOutcomeFailed`      | LOCAL_MCP_REPORT_OUTCOME_FAILED                                      |
| `ReportToolCallResultRequestOutcomeLocalMcpReportOutcomeUnknown`     | LOCAL_MCP_REPORT_OUTCOME_UNKNOWN                                     |