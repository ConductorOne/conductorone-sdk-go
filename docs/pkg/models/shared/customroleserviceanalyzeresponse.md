# CustomRoleServiceAnalyzeResponse

CustomRoleServiceAnalyzeResponse returns the findings.


## Fields

| Field                                                                         | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `Findings`                                                                    | [][shared.CustomRoleFinding](../../../pkg/models/shared/customrolefinding.md) | :heavy_minus_sign:                                                            | The findings, blocking first.                                                 |
| `Version`                                                                     | `*int64`                                                                      | :heavy_minus_sign:                                                            | The analyzed version number, or 0 for an unsaved definition.                  |