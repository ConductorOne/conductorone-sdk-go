# CustomRoleVersionSelector

CustomRoleVersionSelector picks one version. Set at most one field; when neither is set, the latest version is used.


## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `Pointer`                                                | [*shared.Pointer](../../../pkg/models/shared/pointer.md) | :heavy_minus_sign:                                       | A pointer on the custom role.                            |
| `Version`                                                | `*int64`                                                 | :heavy_minus_sign:                                       | An exact version number.                                 |