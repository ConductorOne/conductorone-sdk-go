# EdgeInferenceTokenRates

Tenant-supplied rates in USD per million tokens.


## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `CacheWriteUsd`                                           | `*float64`                                                | :heavy_minus_sign:                                        | Rate for prompt-cache writes. Omit to use the input rate. |
| `CachedInputUsd`                                          | `*float64`                                                | :heavy_minus_sign:                                        | Rate for cached input. Omit to use the input rate.        |
| `InputUsd`                                                | `*float64`                                                | :heavy_minus_sign:                                        | Rate for uncached input.                                  |
| `OutputUsd`                                               | `*float64`                                                | :heavy_minus_sign:                                        | Rate for output.                                          |