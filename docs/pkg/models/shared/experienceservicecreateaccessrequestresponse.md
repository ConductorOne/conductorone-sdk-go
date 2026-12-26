# ExperienceServiceCreateAccessRequestResponse

The ExperienceServiceCreateAccessRequestResponse message returns the known creation result. A request ID confirms a task exists, not that access was granted.
 Other submission failures are returned as errors, unchanged from ConductorOne.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - created
  - rejected
  - profileAccepted



## Fields

| Field                                                                                              | Type                                                                                               | Required                                                                                           | Description                                                                                        |
| -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `Created`                                                                                          | [*shared.AccessRequestCreated](../../../pkg/models/shared/accessrequestcreated.md)                 | :heavy_minus_sign:                                                                                 | N/A                                                                                                |
| `ProfileAccepted`                                                                                  | [*shared.AccessProfileRequestAccepted](../../../pkg/models/shared/accessprofilerequestaccepted.md) | :heavy_minus_sign:                                                                                 | N/A                                                                                                |
| `Rejected`                                                                                         | [*shared.ActionRejection](../../../pkg/models/shared/actionrejection.md)                           | :heavy_minus_sign:                                                                                 | N/A                                                                                                |