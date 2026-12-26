# ExperienceServiceReassignApprovalResponse

The ExperienceServiceReassignApprovalResponse message returns the accepted task action or a rejection. Refresh the approval to observe reassignment. Rejections come from a check of the current request before the reassignment is sent; they are advisory. If the request changes before the reassignment is applied, the ConductorOne error is returned as an RPC error instead.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - accepted
  - rejected



## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `Accepted`                                                                     | [*shared.TaskActionAccepted](../../../pkg/models/shared/taskactionaccepted.md) | :heavy_minus_sign:                                                             | N/A                                                                            |
| `Rejected`                                                                     | [*shared.ActionRejection](../../../pkg/models/shared/actionrejection.md)       | :heavy_minus_sign:                                                             | N/A                                                                            |