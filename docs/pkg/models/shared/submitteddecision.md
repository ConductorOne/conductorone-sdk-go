# SubmittedDecision

A submitted decision.

This message contains a oneof named outcome. Only a single field of the following list may be set at a time:
  - pending
  - applied
  - failed



## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `Applied`                                                                                | [*shared.SubmittedApplied](../../../pkg/models/shared/submittedapplied.md)               | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Choice`                                                                                 | [*shared.SubmittedDecisionChoice](../../../pkg/models/shared/submitteddecisionchoice.md) | :heavy_minus_sign:                                                                       | The decision.                                                                            |
| `Failed`                                                                                 | [*shared.SubmittedFailed](../../../pkg/models/shared/submittedfailed.md)                 | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Pending`                                                                                | [*shared.SubmittedPending](../../../pkg/models/shared/submittedpending.md)               | :heavy_minus_sign:                                                                       | N/A                                                                                      |