# AccessProfileRequestAccepted

An access-profile request accepted without a single task reference. This identifies the target, not a new request or a completed enrollment. Refresh the catalog and the recipient's visible requests or grants; do not use the profile ID with GetRequest.


## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `AccessProfile`                                                              | [*shared.RequestCatalogRef](../../../pkg/models/shared/requestcatalogref.md) | :heavy_minus_sign:                                                           | N/A                                                                          |
| `RequestedForUserID`                                                         | `*string`                                                                    | :heavy_minus_sign:                                                           | The person the profile was requested for.                                    |