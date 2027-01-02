# ExperienceServiceSaveReviewDecisionsResponse

The ExperienceServiceSaveReviewDecisionsResponse message returns each item's saved decision as read back after saving, or why it was not saved. Saving does not submit decisions.


## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `Results`                                                                           | [][shared.ReviewDecisionResult](../../../pkg/models/shared/reviewdecisionresult.md) | :heavy_minus_sign:                                                                  | One result per input item, in input order.                                          |