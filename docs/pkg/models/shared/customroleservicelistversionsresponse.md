# CustomRoleServiceListVersionsResponse

CustomRoleServiceListVersionsResponse returns one page of versions.


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `List`                                                                        | [][shared.CustomRoleVersion](../../../pkg/models/shared/customroleversion.md) | :heavy_minus_sign:                                                            | The versions on this page, newest first.                                      |
| `NextPageToken`                                                               | `*string`                                                                     | :heavy_minus_sign:                                                            | The token for the next page, empty on the last page.                          |