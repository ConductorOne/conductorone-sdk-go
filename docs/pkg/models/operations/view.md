# View

How much of each version to return. Defaults to basic.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/operations"
)

value := operations.ViewCustomRoleVersionViewUnspecified

// Open enum: custom values can be created with a direct type cast
custom := operations.View("custom_value")
```


## Values

| Name                                   | Value                                  |
| -------------------------------------- | -------------------------------------- |
| `ViewCustomRoleVersionViewUnspecified` | CUSTOM_ROLE_VERSION_VIEW_UNSPECIFIED   |
| `ViewCustomRoleVersionViewBasic`       | CUSTOM_ROLE_VERSION_VIEW_BASIC         |
| `ViewCustomRoleVersionViewFull`        | CUSTOM_ROLE_VERSION_VIEW_FULL          |