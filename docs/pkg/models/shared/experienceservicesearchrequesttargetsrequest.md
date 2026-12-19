# ExperienceServiceSearchRequestTargetsRequest

The ExperienceServiceSearchRequestTargetsRequest message lists people the caller may request access for, as in the ConductorOne request form: the caller, then all enabled users for super administrators and access request administrators or help desk, otherwise the people the caller manages.


## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `PageSize`                                                    | `*int`                                                        | :heavy_minus_sign:                                            | The page size, from 0 to 50. 0 returns the default page size. |
| `PageToken`                                                   | `*string`                                                     | :heavy_minus_sign:                                            | The page token from a previous response.                      |
| `Query`                                                       | `*string`                                                     | :heavy_minus_sign:                                            | Text matched against name and email.                          |