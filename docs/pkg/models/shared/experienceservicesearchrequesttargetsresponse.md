# ExperienceServiceSearchRequestTargetsResponse

The ExperienceServiceSearchRequestTargetsResponse message returns people the caller may request access for. When the caller matches the query, they are listed first on the first page.


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `NextPageToken`                                                    | `*string`                                                          | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |
| `People`                                                           | [][shared.Person](../../../pkg/models/shared/person.md)            | :heavy_minus_sign:                                                 | The people, filtered by policy.                                    |