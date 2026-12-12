# CustomRoleRegistryServiceListResourceTypesResponse

CustomRoleRegistryServiceListResourceTypesResponse returns every resource type in the catalog.


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `CatalogVersion`                                                              | `*int64`                                                                      | :heavy_minus_sign:                                                            | The current action catalog version.                                           |
| `List`                                                                        | [][shared.ResourceTypeEntry](../../../pkg/models/shared/resourcetypeentry.md) | :heavy_minus_sign:                                                            | The resource types, ordered by resource_type.                                 |