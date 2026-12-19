# ExperienceServiceSearchReassignCandidatesRequest

The ExperienceServiceSearchReassignCandidatesRequest message lists people the current step may be reassigned to.


## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `ApprovalID`                                                  | `*string`                                                     | :heavy_minus_sign:                                            | The approval ID.                                              |
| `PageSize`                                                    | `*int`                                                        | :heavy_minus_sign:                                            | The page size, from 0 to 50. 0 returns the default page size. |
| `PageToken`                                                   | `*string`                                                     | :heavy_minus_sign:                                            | The page token from a previous response.                      |
| `Query`                                                       | `*string`                                                     | :heavy_minus_sign:                                            | Text matched against name and email.                          |