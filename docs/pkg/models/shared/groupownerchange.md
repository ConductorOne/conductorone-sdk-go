# GroupOwnerChange

Owners added to and removed from a group in one change.


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `AddEntitlements`                                                             | [][shared.AppEntitlementRef](../../../pkg/models/shared/appentitlementref.md) | :heavy_minus_sign:                                                            | The entitlements added as owners.                                             |
| `AddUserIds`                                                                  | []`string`                                                                    | :heavy_minus_sign:                                                            | The IDs of the users added as owners.                                         |
| `RemoveEntitlements`                                                          | [][shared.AppEntitlementRef](../../../pkg/models/shared/appentitlementref.md) | :heavy_minus_sign:                                                            | The entitlements removed as owners.                                           |
| `RemoveUserIds`                                                               | []`string`                                                                    | :heavy_minus_sign:                                                            | The IDs of the users removed as owners.                                       |