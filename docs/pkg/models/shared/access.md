# Access

Access that can be requested, granted or reviewed: an entitlement, a role within a scope, or an access profile.

This message contains a oneof named access. Only a single field of the following list may be set at a time:
  - entitlement
  - scopeRole
  - accessProfile



## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `AccessProfile`                                                                  | [*shared.AccessProfileAccess](../../../pkg/models/shared/accessprofileaccess.md) | :heavy_minus_sign:                                                               | N/A                                                                              |
| `Entitlement`                                                                    | [*shared.EntitlementAccess](../../../pkg/models/shared/entitlementaccess.md)     | :heavy_minus_sign:                                                               | N/A                                                                              |
| `ScopeRole`                                                                      | [*shared.ScopeRoleAccess](../../../pkg/models/shared/scoperoleaccess.md)         | :heavy_minus_sign:                                                               | N/A                                                                              |