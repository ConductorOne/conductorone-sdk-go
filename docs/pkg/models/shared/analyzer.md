# Analyzer

The analyzer that reported the finding.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.AnalyzerAnalyzerUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Analyzer("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `AnalyzerAnalyzerUnspecified` | ANALYZER_UNSPECIFIED          |
| `AnalyzerAnalyzerValidation`  | ANALYZER_VALIDATION           |
| `AnalyzerAnalyzerLint`        | ANALYZER_LINT                 |
| `AnalyzerAnalyzerContainment` | ANALYZER_CONTAINMENT          |
| `AnalyzerAnalyzerInvariant`   | ANALYZER_INVARIANT            |
| `AnalyzerAnalyzerEscalation`  | ANALYZER_ESCALATION           |
| `AnalyzerAnalyzerMutation`    | ANALYZER_MUTATION             |