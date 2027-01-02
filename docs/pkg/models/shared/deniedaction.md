# DeniedAction

The denied action indicates that the c1.api.policy.v1.ApprovalInstance had an outcome of denied.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `DecisionForm`                                                                         | [*shared.DecisionFormSubmission](../../../pkg/models/shared/decisionformsubmission.md) | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `DeniedAt`                                                                             | [*time.Time](https://pkg.go.dev/time#Time)                                             | :heavy_minus_sign:                                                                     | N/A                                                                                    |
| `UserID`                                                                               | `*string`                                                                              | :heavy_minus_sign:                                                                     | The UserID that denied this step.                                                      |