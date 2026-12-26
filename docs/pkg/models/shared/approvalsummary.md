# ApprovalSummary

An approval in a list.

This message contains a oneof named status. Only a single field of the following list may be set at a time:
  - awaiting
  - awaitingOthers
  - decided
  - reassigned


This message contains a oneof named details. Only a single field of the following list may be set at a time:
  - visible



## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `Awaiting`                                                                             | [*shared.ApprovalAwaiting](../../../pkg/models/shared/approvalawaiting.md)             | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `AwaitingOthers`                                                                       | [*shared.ApprovalAwaitingOthers](../../../pkg/models/shared/approvalawaitingothers.md) | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `CreatedAt`                                                                            | [*time.Time](https://pkg.go.dev/time#Time)                                             | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `Decided`                                                                              | [*shared.ApprovalDecided](../../../pkg/models/shared/approvaldecided.md)               | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `DueAt`                                                                                | [*time.Time](https://pkg.go.dev/time#Time)                                             | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `ID`                                                                                   | `*string`                                                                              | :heavy_minus_sign:                                                                     | The approval ID.                                                                       |
| `Reassigned`                                                                           | [*shared.ApprovalReassigned](../../../pkg/models/shared/approvalreassigned.md)         | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `StepKind`                                                                             | [*shared.StepKind](../../../pkg/models/shared/stepkind.md)                             | :heavy_minus_sign:                                                                     | The kind of step.                                                                      |
| `Visible`                                                                              | [*shared.ApprovalDetails](../../../pkg/models/shared/approvaldetails.md)               | :heavy_minus_sign:                                                                     | N/A                                                                                    |