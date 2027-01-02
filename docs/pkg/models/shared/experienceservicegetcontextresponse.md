# ExperienceServiceGetContextResponse

The ExperienceServiceGetContextResponse message returns the caller's identity and capabilities.


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `ApprovalsWaiting`                                                 | [*shared.CappedCount](../../../pkg/models/shared/cappedcount.md)   | :heavy_minus_sign:                                                 | N/A                                                                |
| `Capabilities`                                                     | [*shared.Capabilities](../../../pkg/models/shared/capabilities.md) | :heavy_minus_sign:                                                 | N/A                                                                |
| `ReviewsWaiting`                                                   | [*shared.CappedCount](../../../pkg/models/shared/cappedcount.md)   | :heavy_minus_sign:                                                 | N/A                                                                |
| `TenantDisplayName`                                                | `*string`                                                          | :heavy_minus_sign:                                                 | The ConductorOne organization's display name.                      |
| `User`                                                             | [*shared.Person](../../../pkg/models/shared/person.md)             | :heavy_minus_sign:                                                 | N/A                                                                |