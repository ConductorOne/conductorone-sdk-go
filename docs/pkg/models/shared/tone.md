# Tone

How the insight bears on the access decision.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.ToneInsightToneUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Tone("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `ToneInsightToneUnspecified` | INSIGHT_TONE_UNSPECIFIED     |
| `ToneInsightToneNeutral`     | INSIGHT_TONE_NEUTRAL         |
| `ToneInsightTonePositive`    | INSIGHT_TONE_POSITIVE        |
| `ToneInsightToneNegative`    | INSIGHT_TONE_NEGATIVE        |
| `ToneInsightToneAlert`       | INSIGHT_TONE_ALERT           |