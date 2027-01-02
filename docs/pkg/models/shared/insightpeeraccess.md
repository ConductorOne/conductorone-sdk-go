# InsightPeerAccess

How many people in a peer group have the access.

This message contains a oneof named scope. Only a single field of the following list may be set at a time:
  - organization
  - application
  - attribute
  - manager



## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `Application`                                                                        | [*shared.PeerScopeApplication](../../../pkg/models/shared/peerscopeapplication.md)   | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `Attribute`                                                                          | [*shared.PeerScopeAttribute](../../../pkg/models/shared/peerscopeattribute.md)       | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `Manager`                                                                            | [*shared.PeerScopeManager](../../../pkg/models/shared/peerscopemanager.md)           | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `Organization`                                                                       | [*shared.PeerScopeOrganization](../../../pkg/models/shared/peerscopeorganization.md) | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `Total`                                                                              | `*int64`                                                                             | :heavy_minus_sign:                                                                   | The number of people in the group.                                                   |
| `WithAccess`                                                                         | `*int64`                                                                             | :heavy_minus_sign:                                                                   | The number of people in the group who have the access.                               |