# ExperienceServiceListCatalogItemContentsRequest

The ExperienceServiceListCatalogItemContentsRequest message lists the access an access profile includes.

This message contains a oneof named item. Only a single field of the following list may be set at a time:
  - entitlement
  - scopeRole
  - accessProfile



## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `AccessProfile`                                                              | [*shared.RequestCatalogRef](../../../pkg/models/shared/requestcatalogref.md) | :heavy_minus_sign:                                                           | N/A                                                                          |
| `Entitlement`                                                                | [*shared.AppEntitlementRef](../../../pkg/models/shared/appentitlementref.md) | :heavy_minus_sign:                                                           | N/A                                                                          |
| `PageSize`                                                                   | `*int`                                                                       | :heavy_minus_sign:                                                           | The page size, from 0 to 50. 0 returns the default page size.                |
| `PageToken`                                                                  | `*string`                                                                    | :heavy_minus_sign:                                                           | The page token from a previous response.                                     |
| `ScopeRole`                                                                  | [*shared.ScopeRoleRef](../../../pkg/models/shared/scoperoleref.md)           | :heavy_minus_sign:                                                           | N/A                                                                          |