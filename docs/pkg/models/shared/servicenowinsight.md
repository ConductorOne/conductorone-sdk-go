# ServiceNowInsight

One insight about a request, ready to display. Insights are ordered by tone, most severe first.

This message contains a oneof named kind. Only a single field of the following list may be set at a time:
  - cost
  - accountStatus
  - employmentStatus
  - lastUsed
  - risk
  - compliance
  - peerAccess
  - accessConflict
  - externalSecurity



## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `AccessConflict`                                                                         | [*shared.InsightAccessConflict](../../../pkg/models/shared/insightaccessconflict.md)     | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `AccountStatus`                                                                          | [*shared.InsightAccountStatus](../../../pkg/models/shared/insightaccountstatus.md)       | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Compliance`                                                                             | [*shared.InsightCompliance](../../../pkg/models/shared/insightcompliance.md)             | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Cost`                                                                                   | [*shared.InsightCost](../../../pkg/models/shared/insightcost.md)                         | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `EmploymentStatus`                                                                       | [*shared.InsightEmploymentStatus](../../../pkg/models/shared/insightemploymentstatus.md) | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `ExternalSecurity`                                                                       | [*shared.InsightExternalSecurity](../../../pkg/models/shared/insightexternalsecurity.md) | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `ID`                                                                                     | `*string`                                                                                | :heavy_minus_sign:                                                                       | The insight ID.                                                                          |
| `LastUsed`                                                                               | [*shared.InsightLastUsed](../../../pkg/models/shared/insightlastused.md)                 | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `PeerAccess`                                                                             | [*shared.InsightPeerAccess](../../../pkg/models/shared/insightpeeraccess.md)             | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Risk`                                                                                   | [*shared.InsightRisk](../../../pkg/models/shared/insightrisk.md)                         | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Tone`                                                                                   | [*shared.Tone](../../../pkg/models/shared/tone.md)                                       | :heavy_minus_sign:                                                                       | How the insight bears on the access decision.                                            |