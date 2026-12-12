# ExperienceServiceSubmitRequestInformationResponse

The ExperienceServiceSubmitRequestInformationResponse message returns the accepted task action or a rejection from the pre-check. Other failures, including invalid values, are returned as errors. Refresh the request to observe the next policy step.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - accepted
  - rejected



## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `Accepted`                                                                     | [*shared.TaskActionAccepted](../../../pkg/models/shared/taskactionaccepted.md) | :heavy_minus_sign:                                                             | N/A                                                                            |
| `Rejected`                                                                     | [*shared.ActionRejection](../../../pkg/models/shared/actionrejection.md)       | :heavy_minus_sign:                                                             | N/A                                                                            |