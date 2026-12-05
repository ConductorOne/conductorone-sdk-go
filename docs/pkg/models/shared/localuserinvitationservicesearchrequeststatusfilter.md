# LocalUserInvitationServiceSearchRequestStatusFilter

Optional filter by invitation status.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.LocalUserInvitationServiceSearchRequestStatusFilterLocalInvitationStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.LocalUserInvitationServiceSearchRequestStatusFilter("custom_value")
```


## Values

| Name                                                                                  | Value                                                                                 |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `LocalUserInvitationServiceSearchRequestStatusFilterLocalInvitationStatusUnspecified` | LOCAL_INVITATION_STATUS_UNSPECIFIED                                                   |
| `LocalUserInvitationServiceSearchRequestStatusFilterLocalInvitationStatusPending`     | LOCAL_INVITATION_STATUS_PENDING                                                       |
| `LocalUserInvitationServiceSearchRequestStatusFilterLocalInvitationStatusAccepted`    | LOCAL_INVITATION_STATUS_ACCEPTED                                                      |
| `LocalUserInvitationServiceSearchRequestStatusFilterLocalInvitationStatusRevoked`     | LOCAL_INVITATION_STATUS_REVOKED                                                       |
| `LocalUserInvitationServiceSearchRequestStatusFilterLocalInvitationStatusExpired`     | LOCAL_INVITATION_STATUS_EXPIRED                                                       |