# InsightRiskScore

A risk score from an external security tool.


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `Factors`                                                                     | [][shared.InsightRiskFactor](../../../pkg/models/shared/insightriskfactor.md) | :heavy_minus_sign:                                                            | The factors that contribute to the score.                                     |
| `NormalizedScore`                                                             | `*int64`                                                                      | :heavy_minus_sign:                                                            | The score normalized to 0-100. 0 when not available.                          |
| `SourceScore`                                                                 | `*string`                                                                     | :heavy_minus_sign:                                                            | The score as the tool reports it.                                             |