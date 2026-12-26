# MyCredentialsServiceStartEnrollmentRequestCredentialType

Type of credential to enroll. Must be one of the user's allowed_enrollment_types.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.MyCredentialsServiceStartEnrollmentRequestCredentialType("custom_value")
```


## Values

| Name                                                                                       | Value                                                                                      |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypeUnspecified`        | CREDENTIAL_TYPE_UNSPECIFIED                                                                |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypePasskey`            | CREDENTIAL_TYPE_PASSKEY                                                                    |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypePassword`           | CREDENTIAL_TYPE_PASSWORD                                                                   |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypeTotp`               | CREDENTIAL_TYPE_TOTP                                                                       |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypeEmailOtp`           | CREDENTIAL_TYPE_EMAIL_OTP                                                                  |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypeRecoveryCode`       | CREDENTIAL_TYPE_RECOVERY_CODE                                                              |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypeDelegatedGoogle`    | CREDENTIAL_TYPE_DELEGATED_GOOGLE                                                           |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypeDelegatedMicrosoft` | CREDENTIAL_TYPE_DELEGATED_MICROSOFT                                                        |
| `MyCredentialsServiceStartEnrollmentRequestCredentialTypeCredentialTypeUpstreamIdp`        | CREDENTIAL_TYPE_UPSTREAM_IDP                                                               |