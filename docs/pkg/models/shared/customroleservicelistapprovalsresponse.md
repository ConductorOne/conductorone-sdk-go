# CustomRoleServiceListApprovalsResponse

CustomRoleServiceListApprovalsResponse returns one page of approvals.


## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `List`                                                                          | [][shared.CustomRoleApproval](../../../pkg/models/shared/customroleapproval.md) | :heavy_minus_sign:                                                              | The approvals on this page, newest first.                                       |
| `NextPageToken`                                                                 | `*string`                                                                       | :heavy_minus_sign:                                                              | The token for the next page, empty on the last page.                            |