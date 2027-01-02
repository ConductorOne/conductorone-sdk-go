# EdgeServiceGetInferenceUsageAttributionResponse

The EdgeServiceGetInferenceUsageAttributionResponse message.


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `Rows`                                                                                  | [][shared.TBUsageAttributionRow](../../../pkg/models/shared/tbusageattributionrow.md)   | :heavy_minus_sign:                                                                      | Highest estimated costs first, breaking ties by token usage and then by attribution ID. |
| `Totals`                                                                                | [*shared.TBUsageAttributionRow](../../../pkg/models/shared/tbusageattributionrow.md)    | :heavy_minus_sign:                                                                      | N/A                                                                                     |