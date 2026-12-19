# MyPasskeyCreationChallenge

MyPasskeyCreationChallenge holds WebAuthn creation options for registering a new passkey.


## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `CreationOptionsJSON`                                                                          | `*string`                                                                                      | :heavy_minus_sign:                                                                             | Serialized WebAuthn PublicKeyCredentialCreationOptionsJSON for navigator.credentials.create(). |