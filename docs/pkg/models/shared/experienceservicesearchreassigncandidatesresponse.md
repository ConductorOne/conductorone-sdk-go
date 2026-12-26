# ExperienceServiceSearchReassignCandidatesResponse

The ExperienceServiceSearchReassignCandidatesResponse message returns enabled people the policy allows. When the policy does not restrict reassignment, any enabled person the caller may see can be returned. Candidates are advisory; ReassignApproval applies the policy again.


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `NextPageToken`                                                    | `*string`                                                          | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |
| `People`                                                           | [][shared.Person](../../../pkg/models/shared/person.md)            | :heavy_minus_sign:                                                 | The candidates.                                                    |