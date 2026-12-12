# ScopeRoleRef

Identifies a (scope, role) pair on an IaaS/sparse-ACL app. The app ID may be
 omitted when the enclosing request already supplies it; handlers validate
 consistency.


## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `AppID`                                                                           | `*string`                                                                         | :heavy_minus_sign:                                                                | The app the (scope, role) pair lives on.                                          |
| `RoleResourceID`                                                                  | `*string`                                                                         | :heavy_minus_sign:                                                                | The resource ID and resource type ID of the role (what permission is granted).    |
| `RoleResourceTypeID`                                                              | `*string`                                                                         | :heavy_minus_sign:                                                                | The roleResourceTypeId field.                                                     |
| `ScopeResourceID`                                                                 | `*string`                                                                         | :heavy_minus_sign:                                                                | The resource ID and resource type ID of the scope (where the permission applies). |
| `ScopeResourceTypeID`                                                             | `*string`                                                                         | :heavy_minus_sign:                                                                | The scopeResourceTypeId field.                                                    |