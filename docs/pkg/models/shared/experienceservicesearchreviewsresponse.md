# ExperienceServiceSearchReviewsResponse

The ExperienceServiceSearchReviewsResponse message returns one page of reviews, in ConductorOne's reviewer list order: most assigned items first, then latest due date.


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `NextPageToken`                                                       | `*string`                                                             | :heavy_minus_sign:                                                    | The token for the next page. Empty when there are no more results.    |
| `Reviews`                                                             | [][shared.ReviewSummary](../../../pkg/models/shared/reviewsummary.md) | :heavy_minus_sign:                                                    | The reviews.                                                          |