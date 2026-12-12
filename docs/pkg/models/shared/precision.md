# Precision

How tightly the entitlement is tied to the duty.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.PrecisionDutyMappingPrecisionUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Precision("custom_value")
```


## Values

| Name                                       | Value                                      |
| ------------------------------------------ | ------------------------------------------ |
| `PrecisionDutyMappingPrecisionUnspecified` | DUTY_MAPPING_PRECISION_UNSPECIFIED         |
| `PrecisionDutyMappingPrecisionExact`       | DUTY_MAPPING_PRECISION_EXACT               |
| `PrecisionDutyMappingPrecisionInclusive`   | DUTY_MAPPING_PRECISION_INCLUSIVE           |