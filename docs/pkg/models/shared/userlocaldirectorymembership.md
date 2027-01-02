# UserLocalDirectoryMembership

UserLocalDirectoryMembership links a user to one of their non-deleted local directory memberships.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `AppID`                                                                                | `*string`                                                                              | :heavy_minus_sign:                                                                     | Application identifier of the local directory. Read-only.                              |
| `AppUserID`                                                                            | `*string`                                                                              | :heavy_minus_sign:                                                                     | App user identifier of the user's membership in this local directory. Read-only.       |
| `DisplayName`                                                                          | `*string`                                                                              | :heavy_minus_sign:                                                                     | Human-readable name of the local directory. Read-only.                                 |
| `Enabled`                                                                              | `*bool`                                                                                | :heavy_minus_sign:                                                                     | Whether the user's membership in this local directory is currently enabled. Read-only. |