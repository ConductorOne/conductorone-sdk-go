# ManagementSource

Authority that manages this credential (ConductorOne or an external identity provider). Read-only.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ManagementSourceUserCredentialManagementSourceUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ManagementSource("custom_value")
```


## Values

| Name                                                        | Value                                                       |
| ----------------------------------------------------------- | ----------------------------------------------------------- |
| `ManagementSourceUserCredentialManagementSourceUnspecified` | USER_CREDENTIAL_MANAGEMENT_SOURCE_UNSPECIFIED               |
| `ManagementSourceUserCredentialManagementSourceC1`          | USER_CREDENTIAL_MANAGEMENT_SOURCE_C1                        |
| `ManagementSourceUserCredentialManagementSourceExternalIdp` | USER_CREDENTIAL_MANAGEMENT_SOURCE_EXTERNAL_IDP              |