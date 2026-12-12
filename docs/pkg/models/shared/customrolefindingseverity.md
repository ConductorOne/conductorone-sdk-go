# CustomRoleFindingSeverity

How the finding affects publishing.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.CustomRoleFindingSeverityFindingSeverityUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.CustomRoleFindingSeverity("custom_value")
```


## Values

| Name                                                  | Value                                                 |
| ----------------------------------------------------- | ----------------------------------------------------- |
| `CustomRoleFindingSeverityFindingSeverityUnspecified` | FINDING_SEVERITY_UNSPECIFIED                          |
| `CustomRoleFindingSeverityFindingSeverityBlocking`    | FINDING_SEVERITY_BLOCKING                             |
| `CustomRoleFindingSeverityFindingSeverityAcknowledge` | FINDING_SEVERITY_ACKNOWLEDGE                          |
| `CustomRoleFindingSeverityFindingSeverityAdvisory`    | FINDING_SEVERITY_ADVISORY                             |