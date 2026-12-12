# TBUsageSummaryBucket

TBUsageSummaryBucket is one point in GetUsageSummary's time series.


## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `BucketStart`                                                          | [*time.Time](https://pkg.go.dev/time#Time)                             | :heavy_minus_sign:                                                     | N/A                                                                    |
| `InputTokens`                                                          | `*string`                                                              | :heavy_minus_sign:                                                     | The inputTokens field.                                                 |
| `OutcomeCounts`                                                        | map[string]`string`                                                    | :heavy_minus_sign:                                                     | Recorded root inference flows counted by outcome class in this bucket. |
| `OutputTokens`                                                         | `*string`                                                              | :heavy_minus_sign:                                                     | The outputTokens field.                                                |