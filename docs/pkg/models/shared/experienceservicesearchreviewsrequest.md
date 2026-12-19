# ExperienceServiceSearchReviewsRequest

The ExperienceServiceSearchReviewsRequest message lists open access reviews where the caller has review items, as in ConductorOne's reviewer list.


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `PageSize`                                                       | `*int`                                                           | :heavy_minus_sign:                                               | The page size, from 0 to 50. 0 returns the default page size.    |
| `PageToken`                                                      | `*string`                                                        | :heavy_minus_sign:                                               | The page token from a previous response.                         |
| `WorkRemainingOnly`                                              | `*bool`                                                          | :heavy_minus_sign:                                               | Return only reviews with items currently assigned to the caller. |