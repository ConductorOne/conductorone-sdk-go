# ExperienceServiceListCatalogItemContentsResponse

The ExperienceServiceListCatalogItemContentsResponse message returns one page of the access an access profile includes, for the caller.
 A page may contain fewer items than requested while next_page_token is set. Credential offerings included in a profile are not listed.


## Fields

| Field                                                              | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `Items`                                                            | [][shared.Access](../../../pkg/models/shared/access.md)            | :heavy_minus_sign:                                                 | The included entitlements and roles within scopes.                 |
| `NextPageToken`                                                    | `*string`                                                          | :heavy_minus_sign:                                                 | The token for the next page. Empty when there are no more results. |