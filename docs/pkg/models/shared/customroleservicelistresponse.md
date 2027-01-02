# CustomRoleServiceListResponse

CustomRoleServiceListResponse returns one page of custom roles.


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `List`                                                                  | [][shared.CustomRoleView](../../../pkg/models/shared/customroleview.md) | :heavy_minus_sign:                                                      | The custom roles on this page.                                          |
| `NextPageToken`                                                         | `*string`                                                               | :heavy_minus_sign:                                                      | The token for the next page, empty on the last page.                    |