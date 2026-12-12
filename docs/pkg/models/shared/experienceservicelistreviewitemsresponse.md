# ExperienceServiceListReviewItemsResponse

The ExperienceServiceListReviewItemsResponse message returns one page of review items.


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `Items`                                                            | [][shared.ReviewItem](../../../pkg/models/shared/reviewitem.md)    | :heavy_minus_sign:                                                 | The items.                                                         |
| `NextPageToken`                                                    | `*string`                                                          | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |