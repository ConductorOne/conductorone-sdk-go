# TBTrafficIdentityRef

TBTrafficIdentityRef references a directory or OAuth administration object.


## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `DisplayName`                                                                             | `*string`                                                                                 | :heavy_minus_sign:                                                                        | Human-readable name, when available.                                                      |
| `ID`                                                                                      | `*string`                                                                                 | :heavy_minus_sign:                                                                        | Unique identifier of the target object.                                                   |
| `Kind`                                                                                    | `*string`                                                                                 | :heavy_minus_sign:                                                                        | Kind of the target: user, service_principal, device, oauth_authorization, or application. |