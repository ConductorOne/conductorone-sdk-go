# TaskAuditAccountCreated

TaskAuditAccountCreated records an account that was created in the app to complete a
 grant because the requester had no account there.


## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `AppID`                                       | `*string`                                     | :heavy_minus_sign:                            | The ID of the app the account was created in. |
| `AppUserID`                                   | `*string`                                     | :heavy_minus_sign:                            | The ID of the created account.                |
| `DisplayName`                                 | `*string`                                     | :heavy_minus_sign:                            | The display name of the created account.      |
| `Email`                                       | `*string`                                     | :heavy_minus_sign:                            | The email address of the created account.     |