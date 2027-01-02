# EffectiveDirectoryValues

The behavior C1 applies: directory_values when set, otherwise the attribute's built-in default. Never UNSPECIFIED for the attributes listed on directory_values.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EffectiveDirectoryValuesUserAttributeMappingDirectoryValuesUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EffectiveDirectoryValues("custom_value")
```


## Values

| Name                                                                     | Value                                                                    |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `EffectiveDirectoryValuesUserAttributeMappingDirectoryValuesUnspecified` | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_UNSPECIFIED                      |
| `EffectiveDirectoryValuesUserAttributeMappingDirectoryValuesInclude`     | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_INCLUDE                          |
| `EffectiveDirectoryValuesUserAttributeMappingDirectoryValuesExclude`     | USER_ATTRIBUTE_MAPPING_DIRECTORY_VALUES_EXCLUDE                          |