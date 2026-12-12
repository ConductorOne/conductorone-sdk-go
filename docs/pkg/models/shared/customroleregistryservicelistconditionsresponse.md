# CustomRoleRegistryServiceListConditionsResponse

CustomRoleRegistryServiceListConditionsResponse returns every matching condition.


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `ConditionRegistryVersion`                                                              | `*int64`                                                                                | :heavy_minus_sign:                                                                      | The current condition registry version.                                                 |
| `List`                                                                                  | [][shared.ConditionRegistryEntry](../../../pkg/models/shared/conditionregistryentry.md) | :heavy_minus_sign:                                                                      | The conditions, ordered by name.                                                        |