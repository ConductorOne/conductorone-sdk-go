# RequestPendingApproval

A request waiting for approval.


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `WaitingOn`                                                                  | [][shared.Person](../../../pkg/models/shared/person.md)                      | :heavy_minus_sign:                                                           | Up to 3 people who must act now.                                             |
| `WaitingOnMore`                                                              | `*bool`                                                                      | :heavy_minus_sign:                                                           | True when more people than listed in waiting_on must act. Show "and others". |