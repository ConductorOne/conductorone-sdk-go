# QueryParamPointer

The version each result carries. Custom roles without it are omitted. Defaults to the latest version.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/operations"
)

value := operations.QueryParamPointerCustomRolePointerUnspecified

// Open enum: custom values can be created with a direct type cast
custom := operations.QueryParamPointer("custom_value")
```


## Values

| Name                                            | Value                                           |
| ----------------------------------------------- | ----------------------------------------------- |
| `QueryParamPointerCustomRolePointerUnspecified` | CUSTOM_ROLE_POINTER_UNSPECIFIED                 |
| `QueryParamPointerCustomRolePointerLatest`      | CUSTOM_ROLE_POINTER_LATEST                      |
| `QueryParamPointerCustomRolePointerDraft`       | CUSTOM_ROLE_POINTER_DRAFT                       |
| `QueryParamPointerCustomRolePointerPublished`   | CUSTOM_ROLE_POINTER_PUBLISHED                   |