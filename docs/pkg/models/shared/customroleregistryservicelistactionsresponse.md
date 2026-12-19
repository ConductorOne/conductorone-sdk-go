# CustomRoleRegistryServiceListActionsResponse

CustomRoleRegistryServiceListActionsResponse returns one page of actions.


## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `CatalogVersion`                                                                | `*int64`                                                                        | :heavy_minus_sign:                                                              | The current action catalog version.                                             |
| `List`                                                                          | [][shared.ActionCatalogEntry](../../../pkg/models/shared/actioncatalogentry.md) | :heavy_minus_sign:                                                              | The actions on this page, ordered by ID.                                        |
| `NextPageToken`                                                                 | `*string`                                                                       | :heavy_minus_sign:                                                              | The token for the next page, empty on the last page.                            |