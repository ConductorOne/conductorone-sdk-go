# PerCredentialDurationCredentialType

The credentialType field.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.PerCredentialDurationCredentialTypeCredentialTypeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.PerCredentialDurationCredentialType("custom_value")
```


## Values

| Name                                                                  | Value                                                                 |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `PerCredentialDurationCredentialTypeCredentialTypeUnspecified`        | CREDENTIAL_TYPE_UNSPECIFIED                                           |
| `PerCredentialDurationCredentialTypeCredentialTypePasskey`            | CREDENTIAL_TYPE_PASSKEY                                               |
| `PerCredentialDurationCredentialTypeCredentialTypePassword`           | CREDENTIAL_TYPE_PASSWORD                                              |
| `PerCredentialDurationCredentialTypeCredentialTypeTotp`               | CREDENTIAL_TYPE_TOTP                                                  |
| `PerCredentialDurationCredentialTypeCredentialTypeEmailOtp`           | CREDENTIAL_TYPE_EMAIL_OTP                                             |
| `PerCredentialDurationCredentialTypeCredentialTypeRecoveryCode`       | CREDENTIAL_TYPE_RECOVERY_CODE                                         |
| `PerCredentialDurationCredentialTypeCredentialTypeDelegatedGoogle`    | CREDENTIAL_TYPE_DELEGATED_GOOGLE                                      |
| `PerCredentialDurationCredentialTypeCredentialTypeDelegatedMicrosoft` | CREDENTIAL_TYPE_DELEGATED_MICROSOFT                                   |
| `PerCredentialDurationCredentialTypeCredentialTypeUpstreamIdp`        | CREDENTIAL_TYPE_UPSTREAM_IDP                                          |