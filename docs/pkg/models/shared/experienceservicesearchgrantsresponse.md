# ExperienceServiceSearchGrantsResponse

The ExperienceServiceSearchGrantsResponse message returns one page of the caller's access, in ConductorOne's native grant search order. The order is stable across pages but is not alphabetical; an application's grants can span pages.


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `Grants`                                                           | [][shared.Grant](../../../pkg/models/shared/grant.md)              | :heavy_minus_sign:                                                 | The grants.                                                        |
| `NextPageToken`                                                    | `*string`                                                          | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |