# Analyzers

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.AnalyzersAnalyzerUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Analyzers("custom_value")
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `AnalyzersAnalyzerUnspecified` | ANALYZER_UNSPECIFIED           |
| `AnalyzersAnalyzerValidation`  | ANALYZER_VALIDATION            |
| `AnalyzersAnalyzerLint`        | ANALYZER_LINT                  |
| `AnalyzersAnalyzerContainment` | ANALYZER_CONTAINMENT           |
| `AnalyzersAnalyzerInvariant`   | ANALYZER_INVARIANT             |
| `AnalyzersAnalyzerEscalation`  | ANALYZER_ESCALATION            |
| `AnalyzersAnalyzerMutation`    | ANALYZER_MUTATION              |