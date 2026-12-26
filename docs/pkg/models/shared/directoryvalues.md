# DirectoryValues

Only valid for Additional Email, Additional Username, Employee ID and Manager.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.DirectoryValuesUserAttributeMappingDirectoryValuesUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.DirectoryValues("custom_value")
```


## Values

| Name                                                            | Value                                                           |
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| `DirectoryValuesUserAttributeMappingDirectoryValuesUnspecified` | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_UNSPECIFIED             |
| `DirectoryValuesUserAttributeMappingDirectoryValuesInclude`     | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_INCLUDE                 |
| `DirectoryValuesUserAttributeMappingDirectoryValuesExclude`     | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_EXCLUDE                 |