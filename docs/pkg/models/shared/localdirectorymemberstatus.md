# LocalDirectoryMemberStatus

Status of the member's account in this local directory. Read-only.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.LocalDirectoryMemberStatusLocalDirectoryMemberStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.LocalDirectoryMemberStatus("custom_value")
```


## Values

| Name                                                              | Value                                                             |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `LocalDirectoryMemberStatusLocalDirectoryMemberStatusUnspecified` | LOCAL_DIRECTORY_MEMBER_STATUS_UNSPECIFIED                         |
| `LocalDirectoryMemberStatusLocalDirectoryMemberStatusEnabled`     | LOCAL_DIRECTORY_MEMBER_STATUS_ENABLED                             |
| `LocalDirectoryMemberStatusLocalDirectoryMemberStatusDisabled`    | LOCAL_DIRECTORY_MEMBER_STATUS_DISABLED                            |