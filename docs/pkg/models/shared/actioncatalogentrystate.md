# ActionCatalogEntryState

Admission state of the action.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ActionCatalogEntryStateRegistryEntryStateUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ActionCatalogEntryState("custom_value")
```


## Values

| Name                                                   | Value                                                  |
| ------------------------------------------------------ | ------------------------------------------------------ |
| `ActionCatalogEntryStateRegistryEntryStateUnspecified` | REGISTRY_ENTRY_STATE_UNSPECIFIED                       |
| `ActionCatalogEntryStateRegistryEntryStateProposed`    | REGISTRY_ENTRY_STATE_PROPOSED                          |
| `ActionCatalogEntryStateRegistryEntryStateAdmitted`    | REGISTRY_ENTRY_STATE_ADMITTED                          |
| `ActionCatalogEntryStateRegistryEntryStateDeprecated`  | REGISTRY_ENTRY_STATE_DEPRECATED                        |