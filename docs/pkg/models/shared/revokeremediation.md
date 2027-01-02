# RevokeRemediation

Whether a revoke decision on this item creates a revocation request, so the decision can be described accurately before and after it is submitted.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.RevokeRemediationRevokeRemediationUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.RevokeRemediation("custom_value")
```


## Values

| Name                                               | Value                                              |
| -------------------------------------------------- | -------------------------------------------------- |
| `RevokeRemediationRevokeRemediationUnspecified`    | REVOKE_REMEDIATION_UNSPECIFIED                     |
| `RevokeRemediationRevokeRemediationCreatesRequest` | REVOKE_REMEDIATION_CREATES_REQUEST                 |
| `RevokeRemediationRevokeRemediationNone`           | REVOKE_REMEDIATION_NONE                            |