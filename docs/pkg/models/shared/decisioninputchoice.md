# DecisionInputChoice

The decision.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.DecisionInputChoiceReviewChoiceUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.DecisionInputChoice("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `DecisionInputChoiceReviewChoiceUnspecified` | REVIEW_CHOICE_UNSPECIFIED                    |
| `DecisionInputChoiceReviewChoiceCertify`     | REVIEW_CHOICE_CERTIFY                        |
| `DecisionInputChoiceReviewChoiceRevoke`      | REVIEW_CHOICE_REVOKE                         |