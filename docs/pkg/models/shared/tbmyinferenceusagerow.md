# TBMyInferenceUsageRow

TBMyInferenceUsageRow is one grouped bucket of the calling user's inference
 usage, keyed by time bucket, application, Edge, model route, provider, and
 upstream model.


## Fields

| Field                                      | Type                                       | Required                                   | Description                                |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `AppID`                                    | `*string`                                  | :heavy_minus_sign:                         | The appId field.                           |
| `BillableOutputTokens`                     | `*string`                                  | :heavy_minus_sign:                         | The billableOutputTokens field.            |
| `BucketStart`                              | [*time.Time](https://pkg.go.dev/time#Time) | :heavy_minus_sign:                         | N/A                                        |
| `CacheReadTokens`                          | `*string`                                  | :heavy_minus_sign:                         | The cacheReadTokens field.                 |
| `CacheWriteTokens`                         | `*string`                                  | :heavy_minus_sign:                         | The cacheWriteTokens field.                |
| `CostNanoUsd`                              | `*int64`                                   | :heavy_minus_sign:                         | The costNanoUsd field.                     |
| `EdgeID`                                   | `*string`                                  | :heavy_minus_sign:                         | The edgeId field.                          |
| `InputTokens`                              | `*string`                                  | :heavy_minus_sign:                         | The inputTokens field.                     |
| `JudgeCostNanoUsd`                         | `*int64`                                   | :heavy_minus_sign:                         | The judgeCostNanoUsd field.                |
| `MissingUsageRequests`                     | `*string`                                  | :heavy_minus_sign:                         | The missingUsageRequests field.            |
| `ModelRoute`                               | `*string`                                  | :heavy_minus_sign:                         | The modelRoute field.                      |
| `OutputTokens`                             | `*string`                                  | :heavy_minus_sign:                         | The outputTokens field.                    |
| `PricedRequests`                           | `*string`                                  | :heavy_minus_sign:                         | The pricedRequests field.                  |
| `ProviderID`                               | `*string`                                  | :heavy_minus_sign:                         | The providerId field.                      |
| `ReasoningTokens`                          | `*string`                                  | :heavy_minus_sign:                         | The reasoningTokens field.                 |
| `RequestCount`                             | `*string`                                  | :heavy_minus_sign:                         | The requestCount field.                    |
| `UnpricedRequests`                         | `*string`                                  | :heavy_minus_sign:                         | The unpricedRequests field.                |
| `UpstreamModel`                            | `*string`                                  | :heavy_minus_sign:                         | The upstreamModel field.                   |