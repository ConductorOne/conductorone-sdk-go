# TaskSource

The channel through which this task was created.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.TaskSourceSourceUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.TaskSource("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `TaskSourceSourceUnspecified`   | SOURCE_UNSPECIFIED              |
| `TaskSourceSourceC1`            | SOURCE_C1                       |
| `TaskSourceSourceJira`          | SOURCE_JIRA                     |
| `TaskSourceSourceSlack`         | SOURCE_SLACK                    |
| `TaskSourceSourceCopilotAgents` | SOURCE_COPILOT_AGENTS           |
| `TaskSourceSourceServicenow`    | SOURCE_SERVICENOW               |