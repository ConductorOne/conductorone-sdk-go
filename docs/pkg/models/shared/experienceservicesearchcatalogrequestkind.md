# ExperienceServiceSearchCatalogRequestKind

The kind of item to list. Required.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ExperienceServiceSearchCatalogRequestKindCatalogItemKindUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.ExperienceServiceSearchCatalogRequestKind("custom_value")
```


## Values

| Name                                                                             | Value                                                                            |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ExperienceServiceSearchCatalogRequestKindCatalogItemKindUnspecified`            | CATALOG_ITEM_KIND_UNSPECIFIED                                                    |
| `ExperienceServiceSearchCatalogRequestKindCatalogItemKindEntitlementOrScopeRole` | CATALOG_ITEM_KIND_ENTITLEMENT_OR_SCOPE_ROLE                                      |
| `ExperienceServiceSearchCatalogRequestKindCatalogItemKindAccessProfile`          | CATALOG_ITEM_KIND_ACCESS_PROFILE                                                 |