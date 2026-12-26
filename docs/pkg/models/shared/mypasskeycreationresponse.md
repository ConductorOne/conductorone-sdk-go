# MyPasskeyCreationResponse

MyPasskeyCreationResponse holds the browser's WebAuthn registration result for a new passkey.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `RegistrationResponseJSON`                                                             | `*string`                                                                              | :heavy_minus_sign:                                                                     | Serialized WebAuthn RegistrationResponseJSON returned by PublicKeyCredential.toJSON(). |