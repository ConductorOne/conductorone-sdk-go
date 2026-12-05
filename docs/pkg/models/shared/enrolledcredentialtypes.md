# EnrolledCredentialTypes

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EnrolledCredentialTypesCredentialTypeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EnrolledCredentialTypes("custom_value")
```


## Values

| Name                                                      | Value                                                     |
| --------------------------------------------------------- | --------------------------------------------------------- |
| `EnrolledCredentialTypesCredentialTypeUnspecified`        | CREDENTIAL_TYPE_UNSPECIFIED                               |
| `EnrolledCredentialTypesCredentialTypePasskey`            | CREDENTIAL_TYPE_PASSKEY                                   |
| `EnrolledCredentialTypesCredentialTypePassword`           | CREDENTIAL_TYPE_PASSWORD                                  |
| `EnrolledCredentialTypesCredentialTypeTotp`               | CREDENTIAL_TYPE_TOTP                                      |
| `EnrolledCredentialTypesCredentialTypeEmailOtp`           | CREDENTIAL_TYPE_EMAIL_OTP                                 |
| `EnrolledCredentialTypesCredentialTypeRecoveryCode`       | CREDENTIAL_TYPE_RECOVERY_CODE                             |
| `EnrolledCredentialTypesCredentialTypeDelegatedGoogle`    | CREDENTIAL_TYPE_DELEGATED_GOOGLE                          |
| `EnrolledCredentialTypesCredentialTypeDelegatedMicrosoft` | CREDENTIAL_TYPE_DELEGATED_MICROSOFT                       |
| `EnrolledCredentialTypesCredentialTypeUpstreamIdp`        | CREDENTIAL_TYPE_UPSTREAM_IDP                              |