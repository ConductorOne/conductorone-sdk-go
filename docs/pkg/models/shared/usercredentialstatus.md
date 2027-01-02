# UserCredentialStatus

Current administrative lifecycle state of this credential. Read-only.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.UserCredentialStatusUserCredentialStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.UserCredentialStatus("custom_value")
```


## Values

| Name                                                  | Value                                                 |
| ----------------------------------------------------- | ----------------------------------------------------- |
| `UserCredentialStatusUserCredentialStatusUnspecified` | USER_CREDENTIAL_STATUS_UNSPECIFIED                    |
| `UserCredentialStatusUserCredentialStatusActive`      | USER_CREDENTIAL_STATUS_ACTIVE                         |
| `UserCredentialStatusUserCredentialStatusDisabled`    | USER_CREDENTIAL_STATUS_DISABLED                       |
| `UserCredentialStatusUserCredentialStatusExpired`     | USER_CREDENTIAL_STATUS_EXPIRED                        |
| `UserCredentialStatusUserCredentialStatusRevoked`     | USER_CREDENTIAL_STATUS_REVOKED                        |