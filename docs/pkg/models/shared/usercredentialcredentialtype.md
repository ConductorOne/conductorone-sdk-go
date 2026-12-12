# UserCredentialCredentialType

Type of sign-in credential (for example passkey, authenticator app, password, or upstream identity provider). Read-only.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.UserCredentialCredentialTypeCredentialTypeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.UserCredentialCredentialType("custom_value")
```


## Values

| Name                                                           | Value                                                          |
| -------------------------------------------------------------- | -------------------------------------------------------------- |
| `UserCredentialCredentialTypeCredentialTypeUnspecified`        | CREDENTIAL_TYPE_UNSPECIFIED                                    |
| `UserCredentialCredentialTypeCredentialTypePasskey`            | CREDENTIAL_TYPE_PASSKEY                                        |
| `UserCredentialCredentialTypeCredentialTypePassword`           | CREDENTIAL_TYPE_PASSWORD                                       |
| `UserCredentialCredentialTypeCredentialTypeTotp`               | CREDENTIAL_TYPE_TOTP                                           |
| `UserCredentialCredentialTypeCredentialTypeEmailOtp`           | CREDENTIAL_TYPE_EMAIL_OTP                                      |
| `UserCredentialCredentialTypeCredentialTypeRecoveryCode`       | CREDENTIAL_TYPE_RECOVERY_CODE                                  |
| `UserCredentialCredentialTypeCredentialTypeDelegatedGoogle`    | CREDENTIAL_TYPE_DELEGATED_GOOGLE                               |
| `UserCredentialCredentialTypeCredentialTypeDelegatedMicrosoft` | CREDENTIAL_TYPE_DELEGATED_MICROSOFT                            |
| `UserCredentialCredentialTypeCredentialTypeUpstreamIdp`        | CREDENTIAL_TYPE_UPSTREAM_IDP                                   |