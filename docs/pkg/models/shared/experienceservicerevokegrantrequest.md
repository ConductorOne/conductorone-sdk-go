# ExperienceServiceRevokeGrantRequest

The ExperienceServiceRevokeGrantRequest message requests revocation of the caller's own access.


## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `Grant`                                                                                            | [*shared.AppEntitlementUserBindingRef](../../../pkg/models/shared/appentitlementuserbindingref.md) | :heavy_minus_sign:                                                                                 | N/A                                                                                                |
| `Justification`                                                                                    | `*string`                                                                                          | :heavy_minus_sign:                                                                                 | Why the access is no longer needed.                                                                |