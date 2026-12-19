# ExperienceServiceSaveReviewDecisionsRequest

The ExperienceServiceSaveReviewDecisionsRequest message saves decisions without submitting them.


## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `Decisions`                                                            | [][shared.DecisionInput](../../../pkg/models/shared/decisioninput.md)  | :heavy_minus_sign:                                                     | The decisions to save, from 1 to 100. Each item is checked separately. |
| `ReviewID`                                                             | `*string`                                                              | :heavy_minus_sign:                                                     | The review ID.                                                         |