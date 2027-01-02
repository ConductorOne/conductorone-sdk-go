# C1APIEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucket

Time bucket granularity. Defaults to TB_TIME_BUCKET_DAY when unset;
 accepts TB_TIME_BUCKET_DAY or TB_TIME_BUCKET_HOUR.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/operations"
)

value := operations.C1APIEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucketTbTimeBucketUnspecified

// Open enum: custom values can be created with a direct type cast
custom := operations.C1APIEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucket("custom_value")
```


## Values

| Name                                                                                  | Value                                                                                 |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `C1APIEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucketTbTimeBucketUnspecified`    | TB_TIME_BUCKET_UNSPECIFIED                                                            |
| `C1APIEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucketTbTimeBucketHour`           | TB_TIME_BUCKET_HOUR                                                                   |
| `C1APIEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucketTbTimeBucketDay`            | TB_TIME_BUCKET_DAY                                                                    |
| `C1APIEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucketTbTimeBucketFiveMinutes`    | TB_TIME_BUCKET_FIVE_MINUTES                                                           |
| `C1APIEdgeV1EdgeServiceGetMyInferenceUsageQueryParamBucketTbTimeBucketFifteenMinutes` | TB_TIME_BUCKET_FIFTEEN_MINUTES                                                        |