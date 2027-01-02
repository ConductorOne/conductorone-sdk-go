# MyCredentialInput

MyCredential represents a sign-in credential enrolled for the currently authenticated user.

This message contains a oneof named details. Only a single field of the following list may be set at a time:
  - passkey



## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `DisplayName`                                                                        | `*string`                                                                            | :heavy_minus_sign:                                                                   | Human-readable name for this credential.                                             |
| `Passkey`                                                                            | [*shared.MyPasskeyDetailsInput](../../../pkg/models/shared/mypasskeydetailsinput.md) | :heavy_minus_sign:                                                                   | N/A                                                                                  |