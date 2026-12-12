# EdgeInferenceTokenRates

Tenant-supplied rates in USD per million tokens.


## Fields

| Field                                              | Type                                               | Required                                           | Description                                        |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `CachedInputUsd`                                   | `*float64`                                         | :heavy_minus_sign:                                 | Rate for cached input. Omit to use the input rate. |
| `InputUsd`                                         | `*float64`                                         | :heavy_minus_sign:                                 | Rate for uncached input.                           |
| `OutputUsd`                                        | `*float64`                                         | :heavy_minus_sign:                                 | Rate for output.                                   |