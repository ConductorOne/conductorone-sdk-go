# ~~EnrollmentRequired~~

EnrollmentRequired tells the user to enroll a credential before continuing.

 Deprecated: Sign-in policies use Allow with a floor_level or Deny.

> :warning: **DEPRECATED**: This will be removed in a future release, please migrate away from it as soon as possible.


## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `CredentialTypes`                                                                              | [][shared.CredentialTypes](../../../pkg/models/shared/credentialtypes.md)                      | :heavy_minus_sign:                                                                             | The credential types the user may enroll. Empty means "complete identity<br/> verification first". |