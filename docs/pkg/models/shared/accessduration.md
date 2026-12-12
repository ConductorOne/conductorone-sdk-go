# AccessDuration

How long requested or granted access lasts.

This message contains a oneof named length. Only a single field of the following list may be set at a time:
  - duration
  - untilRevoked



## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `Duration`                                                         | `*string`                                                          | :heavy_minus_sign:                                                 | N/A                                                                |
| `ExpiresAt`                                                        | [*time.Time](https://pkg.go.dev/time#Time)                         | :heavy_minus_sign:                                                 | N/A                                                                |
| `Label`                                                            | `*string`                                                          | :heavy_minus_sign:                                                 | The display label, such as "30 days" or "Until revoked".           |
| `UntilRevoked`                                                     | [*shared.UntilRevoked](../../../pkg/models/shared/untilrevoked.md) | :heavy_minus_sign:                                                 | N/A                                                                |