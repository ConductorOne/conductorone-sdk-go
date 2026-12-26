# ExperienceServiceDecideApprovalResponse

The ExperienceServiceDecideApprovalResponse message returns the accepted task action, a ConductorOne handoff, or a rejection. Refresh the approval after acceptance; the policy and fulfillment may still be processing. Rejections come from a check of the current request before the decision is sent; they are advisory. If the request changes before the decision is applied, the ConductorOne error is returned as an RPC error instead.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - accepted
  - rejected
  - continueInC1



## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `Accepted`                                                                     | [*shared.TaskActionAccepted](../../../pkg/models/shared/taskactionaccepted.md) | :heavy_minus_sign:                                                             | N/A                                                                            |
| `ContinueInC1`                                                                 | [*shared.ContinueInC1](../../../pkg/models/shared/continueinc1.md)             | :heavy_minus_sign:                                                             | N/A                                                                            |
| `Rejected`                                                                     | [*shared.ActionRejection](../../../pkg/models/shared/actionrejection.md)       | :heavy_minus_sign:                                                             | N/A                                                                            |