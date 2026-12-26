# AllowedEnrollmentTypes

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.AllowedEnrollmentTypesCredentialTypeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.AllowedEnrollmentTypes("custom_value")
```


## Values

| Name                                                     | Value                                                    |
| -------------------------------------------------------- | -------------------------------------------------------- |
| `AllowedEnrollmentTypesCredentialTypeUnspecified`        | CREDENTIAL_TYPE_UNSPECIFIED                              |
| `AllowedEnrollmentTypesCredentialTypePasskey`            | CREDENTIAL_TYPE_PASSKEY                                  |
| `AllowedEnrollmentTypesCredentialTypePassword`           | CREDENTIAL_TYPE_PASSWORD                                 |
| `AllowedEnrollmentTypesCredentialTypeTotp`               | CREDENTIAL_TYPE_TOTP                                     |
| `AllowedEnrollmentTypesCredentialTypeEmailOtp`           | CREDENTIAL_TYPE_EMAIL_OTP                                |
| `AllowedEnrollmentTypesCredentialTypeRecoveryCode`       | CREDENTIAL_TYPE_RECOVERY_CODE                            |
| `AllowedEnrollmentTypesCredentialTypeDelegatedGoogle`    | CREDENTIAL_TYPE_DELEGATED_GOOGLE                         |
| `AllowedEnrollmentTypesCredentialTypeDelegatedMicrosoft` | CREDENTIAL_TYPE_DELEGATED_MICROSOFT                      |
| `AllowedEnrollmentTypesCredentialTypeUpstreamIdp`        | CREDENTIAL_TYPE_UPSTREAM_IDP                             |