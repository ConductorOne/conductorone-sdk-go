# InsightExternalSecurity

A finding from an external security tool.

This message contains a oneof named finding. Only a single field of the following list may be set at a time:
  - riskScore
  - issue



## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `Issue`                                                                                          | [*shared.InsightSecurityIssue](../../../pkg/models/shared/insightsecurityissue.md)               | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `RiskScore`                                                                                      | [*shared.InsightRiskScore](../../../pkg/models/shared/insightriskscore.md)                       | :heavy_minus_sign:                                                                               | N/A                                                                                              |
| `Source`                                                                                         | `*string`                                                                                        | :heavy_minus_sign:                                                                               | The display name of the app that reported the finding. Empty when the caller cannot see the app. |