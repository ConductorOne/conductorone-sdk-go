# ExperienceServiceDiscardReviewDecisionsResponse

The ExperienceServiceDiscardReviewDecisionsResponse message returns each item's discard result as read back after discarding. Decisions already locked for submission are not discarded.


## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `Results`                                                                           | [][shared.ReviewDecisionResult](../../../pkg/models/shared/reviewdecisionresult.md) | :heavy_minus_sign:                                                                  | One result per input item, in input order.                                          |