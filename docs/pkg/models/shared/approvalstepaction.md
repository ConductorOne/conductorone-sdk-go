# ApprovalStepAction

What an approval step asks of the caller.

This message contains a oneof named decide. Only a single field of the following list may be set at a time:
  - allowed
  - blocked



## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `Allowed`                                                                       | [*shared.DecideAllowed](../../../pkg/models/shared/decideallowed.md)            | :heavy_minus_sign:                                                              | N/A                                                                             |
| `ApproveCommentRequired`                                                        | `*bool`                                                                         | :heavy_minus_sign:                                                              | True when a comment is required to approve.                                     |
| `Blocked`                                                                       | [*shared.DecideBlocked](../../../pkg/models/shared/decideblocked.md)            | :heavy_minus_sign:                                                              | N/A                                                                             |
| `ContinueInC1`                                                                  | [*shared.ContinueInC1](../../../pkg/models/shared/continueinc1.md)              | :heavy_minus_sign:                                                              | N/A                                                                             |
| `DenyCommentRequired`                                                           | `*bool`                                                                         | :heavy_minus_sign:                                                              | True when a comment is required to deny.                                        |
| `VerificationRequired`                                                          | `*bool`                                                                         | :heavy_minus_sign:                                                              | True when approving requires identity verification in the ConductorOne web app. |