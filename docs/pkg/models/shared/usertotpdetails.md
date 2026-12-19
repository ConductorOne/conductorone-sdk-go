# UserTotpDetails

UserTotpDetails holds non-secret administrative metadata for an authenticator app (TOTP) credential.


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `Digits`                                                                           | `*int64`                                                                           | :heavy_minus_sign:                                                                 | Number of digits in each generated one-time code. Read-only.                       |
| `PeriodSeconds`                                                                    | `*int64`                                                                           | :heavy_minus_sign:                                                                 | Time period in seconds for which each generated one-time code is valid. Read-only. |