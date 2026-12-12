# ExperienceServiceDiscardReviewDecisionsRequest

The ExperienceServiceDiscardReviewDecisionsRequest message discards saved decisions. Submitted decisions are not affected.


## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `ItemIds`                                                  | []`string`                                                 | :heavy_minus_sign:                                         | The items whose saved decisions to discard, from 1 to 100. |
| `ReviewID`                                                 | `*string`                                                  | :heavy_minus_sign:                                         | The review ID.                                             |