# EdgeVaultSecretRef

EdgeVaultSecretRef identifies a version-pinned secret in Tenant Vault.


## Fields

| Field                                          | Type                                           | Required                                       | Description                                    |
| ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `ContentType`                                  | `*string`                                      | :heavy_minus_sign:                             | Secret content type. Must be api_key.          |
| `ExpectedSecretVersion`                        | `*string`                                      | :heavy_minus_sign:                             | Active secret version required by this header. |
| `SecretID`                                     | `*string`                                      | :heavy_minus_sign:                             | Secret to read.                                |
| `VaultBoundaryID`                              | `*string`                                      | :heavy_minus_sign:                             | Vault containing the secret.                   |