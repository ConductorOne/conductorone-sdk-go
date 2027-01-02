# MCPServerUserHeader

MCPServerUserHeader is a header the connecting user supplies a value for.


## Fields

| Field                                                         | Type                                                          | Required                                                      | Description                                                   |
| ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| `Name`                                                        | `*string`                                                     | :heavy_minus_sign:                                            | HTTP header name.                                             |
| `Secret`                                                      | `*bool`                                                       | :heavy_minus_sign:                                            | Whether the value is a secret, so the input should be masked. |