# UsableEdgeInferencePricing

UsableEdgeInferencePricing describes fixed-point token pricing for an
 inference route, in nano-USD per 1,000,000 tokens (for example, $3.00 per
 million tokens is 3000000000).


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `CacheReadNanoPerMtok`                                           | `*int64`                                                         | :heavy_minus_sign:                                               | Cached input read token price in nano-USD per 1,000,000 tokens.  |
| `CacheWriteNanoPerMtok`                                          | `*int64`                                                         | :heavy_minus_sign:                                               | Cached input write token price in nano-USD per 1,000,000 tokens. |
| `InputNanoPerMtok`                                               | `*int64`                                                         | :heavy_minus_sign:                                               | Input token price in nano-USD per 1,000,000 tokens.              |
| `OutputNanoPerMtok`                                              | `*int64`                                                         | :heavy_minus_sign:                                               | Output token price in nano-USD per 1,000,000 tokens.             |