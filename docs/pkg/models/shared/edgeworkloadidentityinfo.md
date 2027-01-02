# EdgeWorkloadIdentityInfo

The EdgeWorkloadIdentityInfo message.


## Fields

| Field                                 | Type                                  | Required                              | Description                           |
| ------------------------------------- | ------------------------------------- | ------------------------------------- | ------------------------------------- |
| `IssuerURL`                           | `*string`                             | :heavy_minus_sign:                    | OIDC issuer URL for this tenant.      |
| `JwksURL`                             | `*string`                             | :heavy_minus_sign:                    | URL of the issuer's JSON Web Key Set. |
| `Subject`                             | `*string`                             | :heavy_minus_sign:                    | Stable OIDC subject for this Edge.    |