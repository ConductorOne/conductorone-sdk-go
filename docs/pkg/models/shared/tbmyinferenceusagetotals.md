# TBMyInferenceUsageTotals

TBMyInferenceUsageTotals aggregates the calling user's inference requests,
 tokens, and estimated costs across the requested time window.


## Fields

| Field                           | Type                            | Required                        | Description                     |
| ------------------------------- | ------------------------------- | ------------------------------- | ------------------------------- |
| `BillableOutputTokens`          | `*string`                       | :heavy_minus_sign:              | The billableOutputTokens field. |
| `CacheReadTokens`               | `*string`                       | :heavy_minus_sign:              | The cacheReadTokens field.      |
| `CacheWriteTokens`              | `*string`                       | :heavy_minus_sign:              | The cacheWriteTokens field.     |
| `CostNanoUsd`                   | `*int64`                        | :heavy_minus_sign:              | The costNanoUsd field.          |
| `InputTokens`                   | `*string`                       | :heavy_minus_sign:              | The inputTokens field.          |
| `JudgeCostNanoUsd`              | `*int64`                        | :heavy_minus_sign:              | The judgeCostNanoUsd field.     |
| `MissingUsageRequests`          | `*string`                       | :heavy_minus_sign:              | The missingUsageRequests field. |
| `OutputTokens`                  | `*string`                       | :heavy_minus_sign:              | The outputTokens field.         |
| `PricedRequests`                | `*string`                       | :heavy_minus_sign:              | The pricedRequests field.       |
| `ReasoningTokens`               | `*string`                       | :heavy_minus_sign:              | The reasoningTokens field.      |
| `RequestCount`                  | `*string`                       | :heavy_minus_sign:              | The requestCount field.         |
| `UnpricedRequests`              | `*string`                       | :heavy_minus_sign:              | The unpricedRequests field.     |