# Bucket

Bucket width for the usage-over-time table. Unspecified uses hourly buckets.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.BucketTbTimeBucketUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.Bucket("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `BucketTbTimeBucketUnspecified`    | TB_TIME_BUCKET_UNSPECIFIED         |
| `BucketTbTimeBucketHour`           | TB_TIME_BUCKET_HOUR                |
| `BucketTbTimeBucketDay`            | TB_TIME_BUCKET_DAY                 |
| `BucketTbTimeBucketFiveMinutes`    | TB_TIME_BUCKET_FIVE_MINUTES        |
| `BucketTbTimeBucketFifteenMinutes` | TB_TIME_BUCKET_FIFTEEN_MINUTES     |