# StepKind

The kind of step.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.StepKindStepKindUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.StepKind("custom_value")
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `StepKindStepKindUnspecified`  | STEP_KIND_UNSPECIFIED          |
| `StepKindStepKindApproval`     | STEP_KIND_APPROVAL             |
| `StepKindStepKindInformation`  | STEP_KIND_INFORMATION          |
| `StepKindStepKindProvisioning` | STEP_KIND_PROVISIONING         |