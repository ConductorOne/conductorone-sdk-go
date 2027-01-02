# CustomRoleServicePreviewImpactResponseState

Whether the computation has finished. Summary, digest and deltas are empty until READY.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.CustomRoleServicePreviewImpactResponseStateImpactPreviewStateUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.CustomRoleServicePreviewImpactResponseState("custom_value")
```


## Values

| Name                                                                       | Value                                                                      |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `CustomRoleServicePreviewImpactResponseStateImpactPreviewStateUnspecified` | IMPACT_PREVIEW_STATE_UNSPECIFIED                                           |
| `CustomRoleServicePreviewImpactResponseStateImpactPreviewStateComputing`   | IMPACT_PREVIEW_STATE_COMPUTING                                             |
| `CustomRoleServicePreviewImpactResponseStateImpactPreviewStateReady`       | IMPACT_PREVIEW_STATE_READY                                                 |
| `CustomRoleServicePreviewImpactResponseStateImpactPreviewStateFailed`      | IMPACT_PREVIEW_STATE_FAILED                                                |