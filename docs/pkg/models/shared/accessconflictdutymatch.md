# AccessConflictDutyMatch

AccessConflictDutyMatch is a duty in a conflict monitor's list that an
 entitlement is mapped to.


## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `AppID`                                                                           | `*string`                                                                         | :heavy_minus_sign:                                                                | The app that limits the duty in the list. Empty means entitlements of<br/> every app. |
| `DutyID`                                                                          | `*string`                                                                         | :heavy_minus_sign:                                                                | The identifier of the duty.                                                       |
| `Precision`                                                                       | [*shared.Precision](../../../pkg/models/shared/precision.md)                      | :heavy_minus_sign:                                                                | How tightly the entitlement is tied to the duty.                                  |