# EdgeInferenceModelPricingHistory

EdgeInferenceModelPricingHistory holds the synced dated pricing windows for
 one configured (provider_id, model_id) pair on an Edge.


## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `ModelID`                                                                                       | `*string`                                                                                       | :heavy_minus_sign:                                                                              | Configured upstream model identifier.                                                           |
| `ProviderID`                                                                                    | `*string`                                                                                       | :heavy_minus_sign:                                                                              | Canonical provider identifier (e.g. "openai", "anthropic", "vertex", "bedrock").                |
| `Windows`                                                                                       | [][shared.EdgeInferencePricingWindow](../../../pkg/models/shared/edgeinferencepricingwindow.md) | :heavy_minus_sign:                                                                              | Ordered, non-overlapping forward-only pricing windows.                                          |