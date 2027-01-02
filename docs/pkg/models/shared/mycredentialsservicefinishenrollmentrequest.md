# MyCredentialsServiceFinishEnrollmentRequest

MyCredentialsServiceFinishEnrollmentRequest completes an enrollment started by StartEnrollment.

This message contains a oneof named response. Only a single field of the following list may be set at a time:
  - passkey
  - totp



## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `DisplayName`                                                                                | `*string`                                                                                    | :heavy_minus_sign:                                                                           | Optional custom display name for the newly enrolled credential.                              |
| `Passkey`                                                                                    | [*shared.MyPasskeyCreationResponse](../../../pkg/models/shared/mypasskeycreationresponse.md) | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `Totp`                                                                                       | [*shared.MyTotpEnrollmentResponse](../../../pkg/models/shared/mytotpenrollmentresponse.md)   | :heavy_minus_sign:                                                                           | N/A                                                                                          |