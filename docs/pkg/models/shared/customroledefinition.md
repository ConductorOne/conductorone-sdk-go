# CustomRoleDefinition

CustomRoleDefinition is the authored custom role, schema version 1. Its JSON form is the
 definition validated by the published JSON Schema.


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `Description`                                                                | `*string`                                                                    | :heavy_minus_sign:                                                           | The description of the role.                                                 |
| `DisplayName`                                                                | `*string`                                                                    | :heavy_minus_sign:                                                           | The display name of the role.                                                |
| `ID`                                                                         | `*string`                                                                    | :heavy_minus_sign:                                                           | The server-assigned custom role ID. Empty on create.                         |
| `Rules`                                                                      | [][shared.CustomRoleRule](../../../pkg/models/shared/customrolerule.md)      | :heavy_minus_sign:                                                           | The rules of the role. Rules combine with OR; at least one rule is required. |
| `SchemaVersion`                                                              | `*int64`                                                                     | :heavy_minus_sign:                                                           | Schema version of the definition. Only 1 is accepted.                        |