# ExperienceServiceGetCatalogItemResponse

The ExperienceServiceGetCatalogItemResponse message returns an item, its availability and its request configuration.

This message contains a oneof named availability. Only a single field of the following list may be set at a time:
  - available
  - hasAccess
  - requestPending



## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `Available`                                                                                  | [*shared.CatalogItemAvailable](../../../pkg/models/shared/catalogitemavailable.md)           | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `ContinueInC1`                                                                               | [*shared.ContinueInC1](../../../pkg/models/shared/continueinc1.md)                           | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `HasAccess`                                                                                  | [*shared.CatalogItemHasAccess](../../../pkg/models/shared/catalogitemhasaccess.md)           | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `Item`                                                                                       | [*shared.CatalogItem](../../../pkg/models/shared/catalogitem.md)                             | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `Owners`                                                                                     | [][shared.Person](../../../pkg/models/shared/person.md)                                      | :heavy_minus_sign:                                                                           | Up to 10 app owners shown to requesters. Currently not populated.                            |
| `RequestConfig`                                                                              | [*shared.RequestConfig](../../../pkg/models/shared/requestconfig.md)                         | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `RequestPending`                                                                             | [*shared.CatalogItemRequestPending](../../../pkg/models/shared/catalogitemrequestpending.md) | :heavy_minus_sign:                                                                           | N/A                                                                                          |