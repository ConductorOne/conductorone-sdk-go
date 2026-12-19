# UserAttributeManagementServiceUpdateRequestDirectoryValues

Only valid for Additional Email, Additional Username, Employee ID and Manager.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.UserAttributeManagementServiceUpdateRequestDirectoryValuesUserAttributeMappingDirectoryValuesUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.UserAttributeManagementServiceUpdateRequestDirectoryValues("custom_value")
```


## Values

| Name                                                                                                       | Value                                                                                                      |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `UserAttributeManagementServiceUpdateRequestDirectoryValuesUserAttributeMappingDirectoryValuesUnspecified` | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_UNSPECIFIED                                                        |
| `UserAttributeManagementServiceUpdateRequestDirectoryValuesUserAttributeMappingDirectoryValuesInclude`     | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_INCLUDE                                                            |
| `UserAttributeManagementServiceUpdateRequestDirectoryValuesUserAttributeMappingDirectoryValuesExclude`     | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_EXCLUDE                                                            |