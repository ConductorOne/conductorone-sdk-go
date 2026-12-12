# Target

Whose fact the action changes.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.TargetFactWriteTargetUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Target("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `TargetFactWriteTargetUnspecified` | FACT_WRITE_TARGET_UNSPECIFIED      |
| `TargetFactWriteTargetAnyUser`     | FACT_WRITE_TARGET_ANY_USER         |
| `TargetFactWriteTargetSelf`        | FACT_WRITE_TARGET_SELF             |
| `TargetFactWriteTargetGroup`       | FACT_WRITE_TARGET_GROUP            |