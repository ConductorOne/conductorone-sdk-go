# ExperienceServiceListRequestActivityRequest

The ExperienceServiceListRequestActivityRequest message lists a request's history.


## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `PageSize`                                                    | `*int`                                                        | :heavy_minus_sign:                                            | The page size, from 0 to 50. 0 returns the default page size. |
| `PageToken`                                                   | `*string`                                                     | :heavy_minus_sign:                                            | The page token from a previous response.                      |
| `RequestID`                                                   | `*string`                                                     | :heavy_minus_sign:                                            | The request ID.                                               |