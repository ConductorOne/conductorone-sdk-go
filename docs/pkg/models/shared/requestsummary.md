# RequestSummary

A request in a list.


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `Access`                                                                           | [*shared.Access](../../../pkg/models/shared/access.md)                             | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `CreatedAt`                                                                        | [*time.Time](https://pkg.go.dev/time#Time)                                         | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `ID`                                                                               | `*string`                                                                          | :heavy_minus_sign:                                                                 | The request ID.                                                                    |
| `RequestedBy`                                                                      | [*shared.Person](../../../pkg/models/shared/person.md)                             | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `RequestedFor`                                                                     | [*shared.Person](../../../pkg/models/shared/person.md)                             | :heavy_minus_sign:                                                                 | N/A                                                                                |
| `Status`                                                                           | [*shared.RequestSummaryStatus](../../../pkg/models/shared/requestsummarystatus.md) | :heavy_minus_sign:                                                                 | The request's status.                                                              |