# ExperienceServiceCompleteProvisioningRequestOutcome

The provisioning outcome.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ExperienceServiceCompleteProvisioningRequestOutcomeProvisioningOutcomeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ExperienceServiceCompleteProvisioningRequestOutcome("custom_value")
```


## Values

| Name                                                                                | Value                                                                               |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `ExperienceServiceCompleteProvisioningRequestOutcomeProvisioningOutcomeUnspecified` | PROVISIONING_OUTCOME_UNSPECIFIED                                                    |
| `ExperienceServiceCompleteProvisioningRequestOutcomeProvisioningOutcomeCompleted`   | PROVISIONING_OUTCOME_COMPLETED                                                      |
| `ExperienceServiceCompleteProvisioningRequestOutcomeProvisioningOutcomeFailed`      | PROVISIONING_OUTCOME_FAILED                                                         |