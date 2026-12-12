# UserEffectiveSignInPolicySummaryAllowedMfaTypes

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.UserEffectiveSignInPolicySummaryAllowedMfaTypes("custom_value")
```


## Values

| Name                                                                              | Value                                                                             |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypeUnspecified`        | CREDENTIAL_TYPE_UNSPECIFIED                                                       |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypePasskey`            | CREDENTIAL_TYPE_PASSKEY                                                           |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypePassword`           | CREDENTIAL_TYPE_PASSWORD                                                          |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypeTotp`               | CREDENTIAL_TYPE_TOTP                                                              |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypeEmailOtp`           | CREDENTIAL_TYPE_EMAIL_OTP                                                         |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypeRecoveryCode`       | CREDENTIAL_TYPE_RECOVERY_CODE                                                     |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypeDelegatedGoogle`    | CREDENTIAL_TYPE_DELEGATED_GOOGLE                                                  |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypeDelegatedMicrosoft` | CREDENTIAL_TYPE_DELEGATED_MICROSOFT                                               |
| `UserEffectiveSignInPolicySummaryAllowedMfaTypesCredentialTypeUpstreamIdp`        | CREDENTIAL_TYPE_UPSTREAM_IDP                                                      |