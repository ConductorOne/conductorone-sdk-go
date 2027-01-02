# ExperienceServiceSubmitReviewResponse

The ExperienceServiceSubmitReviewResponse message returns a campaign submission or a ConductorOne handoff. Acceptance does not mean decisions were applied or access revoked. Refresh GetReview and ListReviewItems to observe processing.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - accepted
  - continueInC1



## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `Accepted`                                                                 | [*shared.ReviewSubmission](../../../pkg/models/shared/reviewsubmission.md) | :heavy_minus_sign:                                                         | N/A                                                                        |
| `ContinueInC1`                                                             | [*shared.ContinueInC1](../../../pkg/models/shared/continueinc1.md)         | :heavy_minus_sign:                                                         | N/A                                                                        |