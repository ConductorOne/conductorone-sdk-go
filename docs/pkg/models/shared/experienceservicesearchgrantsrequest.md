# ExperienceServiceSearchGrantsRequest

The ExperienceServiceSearchGrantsRequest message lists the caller's access.


## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `AppID`                                                       | `*string`                                                     | :heavy_minus_sign:                                            | Limit results to one app.                                     |
| `PageSize`                                                    | `*int`                                                        | :heavy_minus_sign:                                            | The page size, from 0 to 50. 0 returns the default page size. |
| `PageToken`                                                   | `*string`                                                     | :heavy_minus_sign:                                            | The page token from a previous response.                      |