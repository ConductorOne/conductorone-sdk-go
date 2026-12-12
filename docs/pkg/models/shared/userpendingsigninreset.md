# UserPendingSignInReset

UserPendingSignInReset summarizes an active administrator-initiated sign-in reset awaiting completion.


## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `CreatedAt`                                                                              | [*time.Time](https://pkg.go.dev/time#Time)                                               | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `ExpiresAt`                                                                              | [*time.Time](https://pkg.go.dev/time#Time)                                               | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `InitiatedByUserID`                                                                      | `*string`                                                                                | :heavy_minus_sign:                                                                       | Identifier of the administrator who initiated the sign-in reset, if recorded. Read-only. |