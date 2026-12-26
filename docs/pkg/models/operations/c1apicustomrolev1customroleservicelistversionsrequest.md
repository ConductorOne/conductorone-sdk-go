# C1APICustomRoleV1CustomRoleServiceListVersionsRequest


## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `CustomRoleID`                                             | `string`                                                   | :heavy_check_mark:                                         | N/A                                                        |
| `PageSize`                                                 | `*int`                                                     | :heavy_minus_sign:                                         | N/A                                                        |
| `PageToken`                                                | `*string`                                                  | :heavy_minus_sign:                                         | N/A                                                        |
| `View`                                                     | [*operations.View](../../../pkg/models/operations/view.md) | :heavy_minus_sign:                                         | How much of each version to return. Defaults to basic.     |