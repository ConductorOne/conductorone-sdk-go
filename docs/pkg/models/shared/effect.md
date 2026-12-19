# Effect

What the action does to the resource.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EffectActionEffectUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Effect("custom_value")
```


## Values

| Name                            | Value                           |
| ------------------------------- | ------------------------------- |
| `EffectActionEffectUnspecified` | ACTION_EFFECT_UNSPECIFIED       |
| `EffectActionEffectRead`        | ACTION_EFFECT_READ              |
| `EffectActionEffectWrite`       | ACTION_EFFECT_WRITE             |
| `EffectActionEffectDestructive` | ACTION_EFFECT_DESTRUCTIVE       |