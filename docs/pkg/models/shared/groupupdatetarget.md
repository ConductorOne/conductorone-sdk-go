# GroupUpdateTarget

A change to one group that a task applies once approved.

This message contains a oneof named change. Only a single field of the following list may be set at a time:
  - owners



## Fields

| Field                                                                      | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `AppID`                                                                    | `*string`                                                                  | :heavy_minus_sign:                                                         | The ID of the group's app.                                                 |
| `AppResourceID`                                                            | `*string`                                                                  | :heavy_minus_sign:                                                         | The ID of the group.                                                       |
| `AppResourceTypeID`                                                        | `*string`                                                                  | :heavy_minus_sign:                                                         | The ID of the group's resource type.                                       |
| `Owners`                                                                   | [*shared.GroupOwnerChange](../../../pkg/models/shared/groupownerchange.md) | :heavy_minus_sign:                                                         | N/A                                                                        |