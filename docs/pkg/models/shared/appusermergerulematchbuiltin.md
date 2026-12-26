# AppUserMergeRuleMatchBuiltin

The built-in rule that matched.
This field is part of the `rule` oneof.
See the documentation for `c1.api.app.v1.AppUserMergeRuleMatch` for more details.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.AppUserMergeRuleMatchBuiltinAppUserMergeBuiltinRuleUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.AppUserMergeRuleMatchBuiltin("custom_value")
```


## Values

| Name                                                              | Value                                                             |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `AppUserMergeRuleMatchBuiltinAppUserMergeBuiltinRuleUnspecified`  | APP_USER_MERGE_BUILTIN_RULE_UNSPECIFIED                           |
| `AppUserMergeRuleMatchBuiltinAppUserMergeBuiltinRulePrimaryEmail` | APP_USER_MERGE_BUILTIN_RULE_PRIMARY_EMAIL                         |
| `AppUserMergeRuleMatchBuiltinAppUserMergeBuiltinRuleAnyEmail`     | APP_USER_MERGE_BUILTIN_RULE_ANY_EMAIL                             |
| `AppUserMergeRuleMatchBuiltinAppUserMergeBuiltinRuleUsername`     | APP_USER_MERGE_BUILTIN_RULE_USERNAME                              |