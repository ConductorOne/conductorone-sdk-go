# ExperienceServiceSearchCatalogResponse

The ExperienceServiceSearchCatalogResponse message returns one page of requestable items. Rows do not say whether the person already has or has requested the item; GetCatalogItem returns that.
 A page may contain fewer items than requested, or none, while next_page_token is set; keep paging until it is empty.
 Credential offerings are not listed.


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `Items`                                                            | [][shared.CatalogItem](../../../pkg/models/shared/catalogitem.md)  | :heavy_minus_sign:                                                 | The requestable items.                                             |
| `NextPageToken`                                                    | `*string`                                                          | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |