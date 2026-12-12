# UserUpstreamIdpDetails

UserUpstreamIdpDetails holds non-secret administrative metadata for an external or delegated identity provider credential.


## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `AuthConfigDisplayName`                                                                           | `*string`                                                                                         | :heavy_minus_sign:                                                                                | Human-readable name of the tenant authentication configuration, when available. Read-only.        |
| `AuthConfigID`                                                                                    | `*string`                                                                                         | :heavy_minus_sign:                                                                                | Identifier of the tenant authentication configuration associated with this credential. Read-only. |