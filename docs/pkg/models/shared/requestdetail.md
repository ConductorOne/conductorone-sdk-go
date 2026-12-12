# RequestDetail

A request with its details and available actions. List its history with ListRequestActivity.

This message contains a oneof named state. Only a single field of the following list may be set at a time:
  - submitted
  - needsInformation
  - pendingApproval
  - provisioning
  - granted
  - notConfirmed
  - denied
  - withdrawn
  - expired
  - failed
  - revokePending
  - revoked



## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `AccountName`                                                                            | `*string`                                                                                | :heavy_minus_sign:                                                                       | The account's display name, when an account was chosen.                                  |
| `Actions`                                                                                | [*shared.RequestActions](../../../pkg/models/shared/requestactions.md)                   | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Denied`                                                                                 | [*shared.RequestDenied](../../../pkg/models/shared/requestdenied.md)                     | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Duration`                                                                               | [*shared.AccessDuration](../../../pkg/models/shared/accessduration.md)                   | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Expired`                                                                                | [*shared.RequestExpired](../../../pkg/models/shared/requestexpired.md)                   | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Failed`                                                                                 | [*shared.RequestFailed](../../../pkg/models/shared/requestfailed.md)                     | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Granted`                                                                                | [*shared.RequestGranted](../../../pkg/models/shared/requestgranted.md)                   | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Justification`                                                                          | `*string`                                                                                | :heavy_minus_sign:                                                                       | The justification given by the requester.                                                |
| `NeedsInformation`                                                                       | [*shared.RequestNeedsInformation](../../../pkg/models/shared/requestneedsinformation.md) | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `NotConfirmed`                                                                           | [*shared.RequestNotConfirmed](../../../pkg/models/shared/requestnotconfirmed.md)         | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `PendingApproval`                                                                        | [*shared.RequestPendingApproval](../../../pkg/models/shared/requestpendingapproval.md)   | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Provisioning`                                                                           | [*shared.RequestProvisioning](../../../pkg/models/shared/requestprovisioning.md)         | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `RevokePending`                                                                          | [*shared.RequestRevokePending](../../../pkg/models/shared/requestrevokepending.md)       | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Revoked`                                                                                | [*shared.RequestRevoked](../../../pkg/models/shared/requestrevoked.md)                   | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Submitted`                                                                              | [*shared.RequestSubmitted](../../../pkg/models/shared/requestsubmitted.md)               | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Summary`                                                                                | [*shared.RequestSummary](../../../pkg/models/shared/requestsummary.md)                   | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Withdrawn`                                                                              | [*shared.RequestWithdrawn](../../../pkg/models/shared/requestwithdrawn.md)               | :heavy_minus_sign:                                                                       | N/A                                                                                      |