# MyCredentialsServiceStartEnrollmentResponse

MyCredentialsServiceStartEnrollmentResponse returns the ceremony identifier and enrollment challenge.

This message contains a oneof named challenge. Only a single field of the following list may be set at a time:
  - passkey
  - totp



## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `CeremonyID`                                                                                   | `*string`                                                                                      | :heavy_minus_sign:                                                                             | Unique identifier for this enrollment ceremony, passed to FinishEnrollment.                    |
| `Passkey`                                                                                      | [*shared.MyPasskeyCreationChallenge](../../../pkg/models/shared/mypasskeycreationchallenge.md) | :heavy_minus_sign:                                                                             | N/A                                                                                            |
| `Totp`                                                                                         | [*shared.MyTotpEnrollmentChallenge](../../../pkg/models/shared/mytotpenrollmentchallenge.md)   | :heavy_minus_sign:                                                                             | N/A                                                                                            |