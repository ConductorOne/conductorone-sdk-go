# ReviewSummary

An access review in a list.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `DisplayName`                                                                          | `*string`                                                                              | :heavy_minus_sign:                                                                     | The review name.                                                                       |
| `DueAt`                                                                                | [*time.Time](https://pkg.go.dev/time#Time)                                             | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `ID`                                                                                   | `*string`                                                                              | :heavy_minus_sign:                                                                     | The review ID.                                                                         |
| `Progress`                                                                             | [*shared.ReviewProgress](../../../pkg/models/shared/reviewprogress.md)                 | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `Status`                                                                               | [*shared.ReviewSummaryStatus](../../../pkg/models/shared/reviewsummarystatus.md)       | :heavy_minus_sign:                                                                     | The review's state for the caller, derived from the caller's progress and submissions. |