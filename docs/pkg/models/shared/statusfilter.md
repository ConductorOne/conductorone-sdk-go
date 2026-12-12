# StatusFilter

Optional filter by member status in this local directory.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.StatusFilterLocalDirectoryMemberStatusUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.StatusFilter("custom_value")
```


## Values

| Name                                                | Value                                               |
| --------------------------------------------------- | --------------------------------------------------- |
| `StatusFilterLocalDirectoryMemberStatusUnspecified` | LOCAL_DIRECTORY_MEMBER_STATUS_UNSPECIFIED           |
| `StatusFilterLocalDirectoryMemberStatusEnabled`     | LOCAL_DIRECTORY_MEMBER_STATUS_ENABLED               |
| `StatusFilterLocalDirectoryMemberStatusDisabled`    | LOCAL_DIRECTORY_MEMBER_STATUS_DISABLED              |