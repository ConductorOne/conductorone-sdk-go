# ConditionRegistryEntryState

Admission state.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ConditionRegistryEntryStateRegistryEntryStateUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ConditionRegistryEntryState("custom_value")
```


## Values

| Name                                                       | Value                                                      |
| ---------------------------------------------------------- | ---------------------------------------------------------- |
| `ConditionRegistryEntryStateRegistryEntryStateUnspecified` | REGISTRY_ENTRY_STATE_UNSPECIFIED                           |
| `ConditionRegistryEntryStateRegistryEntryStateProposed`    | REGISTRY_ENTRY_STATE_PROPOSED                              |
| `ConditionRegistryEntryStateRegistryEntryStateAdmitted`    | REGISTRY_ENTRY_STATE_ADMITTED                              |
| `ConditionRegistryEntryStateRegistryEntryStateDeprecated`  | REGISTRY_ENTRY_STATE_DEPRECATED                            |