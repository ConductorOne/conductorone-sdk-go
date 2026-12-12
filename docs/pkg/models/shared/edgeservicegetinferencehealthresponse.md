# EdgeServiceGetInferenceHealthResponse

The EdgeServiceGetInferenceHealthResponse message.


## Fields

| Field                                                                                         | Type                                                                                          | Required                                                                                      | Description                                                                                   |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| `FailingCallers`                                                                              | [][shared.TBInferenceCallerHealth](../../../pkg/models/shared/tbinferencecallerhealth.md)     | :heavy_minus_sign:                                                                            | Callers with at least one failed request, most failed requests first.                         |
| `Routes`                                                                                      | [][shared.TBInferenceRouteHealth](../../../pkg/models/shared/tbinferenceroutehealth.md)       | :heavy_minus_sign:                                                                            | Per-route figures, most requests first.                                                       |
| `RoutingFailures`                                                                             | [][shared.TBInferenceRoutingFailure](../../../pkg/models/shared/tbinferenceroutingfailure.md) | :heavy_minus_sign:                                                                            | Requested models that failed routing, most failed requests first.                             |