# TBObservedModelTokens

TBObservedModelTokens summarizes one reported token metric for the selected window.


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `AveragePerRequest`                                                                | `*float64`                                                                         | :heavy_minus_sign:                                                                 | Mean observed tokens per request with this metric, including its reported retries. |
| `Total`                                                                            | `*string`                                                                          | :heavy_minus_sign:                                                                 | Sum across contacted attempts that reported this metric.                           |