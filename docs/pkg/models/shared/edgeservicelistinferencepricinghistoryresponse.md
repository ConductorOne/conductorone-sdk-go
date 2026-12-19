# EdgeServiceListInferencePricingHistoryResponse

EdgeServiceListInferencePricingHistoryResponse returns the synced pricing
 history for the Edge's configured inference models.


## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `Models`                                                                                                    | [][shared.EdgeInferenceModelPricingHistory](../../../pkg/models/shared/edgeinferencemodelpricinghistory.md) | :heavy_minus_sign:                                                                                          | Pricing history entries for models configured on this Edge that have synced windows.                        |