# ActivityEvent

An entry in a request's history.

This message contains a oneof named event. Only a single field of the following list may be set at a time:
  - submitted
  - approved
  - denied
  - reassigned
  - informationProvided
  - provisioning
  - granted
  - notConfirmed
  - withdrawn
  - comment
  - expired
  - failed
  - revokeRequested
  - revoked



## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `Approved`                                                                                       | [*shared.ActivityApproved](../../../pkg/models/shared/activityapproved.md)                       | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Comment`                                                                                        | [*shared.ActivityComment](../../../pkg/models/shared/activitycomment.md)                         | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Denied`                                                                                         | [*shared.ActivityDenied](../../../pkg/models/shared/activitydenied.md)                           | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Expired`                                                                                        | [*shared.ActivityExpired](../../../pkg/models/shared/activityexpired.md)                         | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Failed`                                                                                         | [*shared.ActivityFailed](../../../pkg/models/shared/activityfailed.md)                           | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Granted`                                                                                        | [*shared.ActivityGranted](../../../pkg/models/shared/activitygranted.md)                         | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `ID`                                                                                             | `*string`                                                                                        | :heavy_minus_sign:                                                                               | The event ID.                                                                                    |
| `InformationProvided`                                                                            | [*shared.ActivityInformationProvided](../../../pkg/models/shared/activityinformationprovided.md) | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `NotConfirmed`                                                                                   | [*shared.ActivityNotConfirmed](../../../pkg/models/shared/activitynotconfirmed.md)               | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `OccurredAt`                                                                                     | [*time.Time](https://pkg.go.dev/time#Time)                                                       | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Provisioning`                                                                                   | [*shared.ActivityProvisioning](../../../pkg/models/shared/activityprovisioning.md)               | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Reassigned`                                                                                     | [*shared.ActivityReassigned](../../../pkg/models/shared/activityreassigned.md)                   | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `RevokeRequested`                                                                                | [*shared.ActivityRevokeRequested](../../../pkg/models/shared/activityrevokerequested.md)         | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Revoked`                                                                                        | [*shared.ActivityRevoked](../../../pkg/models/shared/activityrevoked.md)                         | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Submitted`                                                                                      | [*shared.ActivitySubmitted](../../../pkg/models/shared/activitysubmitted.md)                     | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Withdrawn`                                                                                      | [*shared.ActivityWithdrawn](../../../pkg/models/shared/activitywithdrawn.md)                     | :heavy_minus_sign:                                                                               | N/A                                                                                              |