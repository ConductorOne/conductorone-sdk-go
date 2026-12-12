# ExperienceServiceWithdrawRequestResponse

The ExperienceServiceWithdrawRequestResponse message returns the accepted withdrawal action or a rejection from the pre-check. Acceptance does not confirm closure: fulfillment work that already started may still complete. Refresh the request to observe its state.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - accepted
  - rejected



## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `Accepted`                                                                     | [*shared.TaskActionAccepted](../../../pkg/models/shared/taskactionaccepted.md) | :heavy_minus_sign:                                                             | N/A                                                                            |
| `Rejected`                                                                     | [*shared.ActionRejection](../../../pkg/models/shared/actionrejection.md)       | :heavy_minus_sign:                                                             | N/A                                                                            |