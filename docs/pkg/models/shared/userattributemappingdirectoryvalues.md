# UserAttributeMappingDirectoryValues

Whether this list attribute also includes values from every directory account linked to the user. Applies to Additional Email, Additional Username, Employee ID and Manager. UNSPECIFIED keeps the attribute's built-in behavior.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.UserAttributeMappingDirectoryValuesUserAttributeMappingDirectoryValuesUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.UserAttributeMappingDirectoryValues("custom_value")
```


## Values

| Name                                                                                | Value                                                                               |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `UserAttributeMappingDirectoryValuesUserAttributeMappingDirectoryValuesUnspecified` | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_UNSPECIFIED                                 |
| `UserAttributeMappingDirectoryValuesUserAttributeMappingDirectoryValuesInclude`     | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_INCLUDE                                     |
| `UserAttributeMappingDirectoryValuesUserAttributeMappingDirectoryValuesExclude`     | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_EXCLUDE                                     |