# EdgeEgressRuleEffect

The effect field.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.EdgeEgressRuleEffectEdgeEgressEffectUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.EdgeEgressRuleEffect("custom_value")
```


## Values

| Name                                              | Value                                             |
| ------------------------------------------------- | ------------------------------------------------- |
| `EdgeEgressRuleEffectEdgeEgressEffectUnspecified` | EDGE_EGRESS_EFFECT_UNSPECIFIED                    |
| `EdgeEgressRuleEffectEdgeEgressEffectAllow`       | EDGE_EGRESS_EFFECT_ALLOW                          |
| `EdgeEgressRuleEffectEdgeEgressEffectDeny`        | EDGE_EGRESS_EFFECT_DENY                           |
| `EdgeEgressRuleEffectEdgeEgressEffectAuthzen`     | EDGE_EGRESS_EFFECT_AUTHZEN                        |