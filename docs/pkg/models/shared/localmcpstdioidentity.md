# LocalMCPStdioIdentity

LocalMCPStdioIdentity describes a configured invocation without env or credential values.


## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `Args`                                                                                             | []`string`                                                                                         | :heavy_minus_sign:                                                                                 | Ordered, sanitized invocation tokens. Replace values unrelated to server identity with [redacted]. |
| `Command`                                                                                          | `*string`                                                                                          | :heavy_minus_sign:                                                                                 | The executable basename, without a path.                                                           |