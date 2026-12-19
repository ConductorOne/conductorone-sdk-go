# ExperienceServiceGetCatalogItemRequest

The ExperienceServiceGetCatalogItemRequest message gets an item, whether the person already has or has requested it, and the configuration used to request it.

This message contains a oneof named item. Only a single field of the following list may be set at a time:
  - entitlement
  - scopeRole
  - accessProfile



## Fields

| Field                                                                                                                            | Type                                                                                                                             | Required                                                                                                                         | Description                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `AccessProfile`                                                                                                                  | [*shared.RequestCatalogRef](../../../pkg/models/shared/requestcatalogref.md)                                                     | :heavy_minus_sign:                                                                                                               | N/A                                                                                                                              |
| `Entitlement`                                                                                                                    | [*shared.AppEntitlementRef](../../../pkg/models/shared/appentitlementref.md)                                                     | :heavy_minus_sign:                                                                                                               | N/A                                                                                                                              |
| `RequestedForUserID`                                                                                                             | `*string`                                                                                                                        | :heavy_minus_sign:                                                                                                               | The person access is requested for. Defaults to the caller. ConductorOne checks whether the caller may request for other people. |
| `ScopeRole`                                                                                                                      | [*shared.ScopeRoleRef](../../../pkg/models/shared/scoperoleref.md)                                                               | :heavy_minus_sign:                                                                                                               | N/A                                                                                                                              |