# AccessProfileAccess

An access profile.


## Fields

| Field                                                                                 | Type                                                                                  | Required                                                                              | Description                                                                           |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `DisplayName`                                                                         | `*string`                                                                             | :heavy_minus_sign:                                                                    | The access profile's display name.                                                    |
| `EntitlementCount`                                                                    | `*int`                                                                                | :heavy_minus_sign:                                                                    | The number of entitlements the profile includes. Absent when the number is not known. |
| `Ref`                                                                                 | [*shared.RequestCatalogRef](../../../pkg/models/shared/requestcatalogref.md)          | :heavy_minus_sign:                                                                    | N/A                                                                                   |