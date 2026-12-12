# Op

How the action changes the fact.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.OpFactWriteOpUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Op("custom_value")
```


## Values

| Name                       | Value                      |
| -------------------------- | -------------------------- |
| `OpFactWriteOpUnspecified` | FACT_WRITE_OP_UNSPECIFIED  |
| `OpFactWriteOpAdd`         | FACT_WRITE_OP_ADD          |
| `OpFactWriteOpRemove`      | FACT_WRITE_OP_REMOVE       |
| `OpFactWriteOpSet`         | FACT_WRITE_OP_SET          |