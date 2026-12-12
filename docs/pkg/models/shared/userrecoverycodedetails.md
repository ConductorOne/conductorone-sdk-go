# UserRecoveryCodeDetails

UserRecoveryCodeDetails holds non-secret count metadata for a recovery code set.


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `RemainingCount`                                                        | `*int`                                                                  | :heavy_minus_sign:                                                      | Number of unused recovery codes remaining in the set. Read-only.        |
| `TotalCount`                                                            | `*int`                                                                  | :heavy_minus_sign:                                                      | Total number of recovery codes originally issued in the set. Read-only. |