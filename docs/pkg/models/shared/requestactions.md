# RequestActions

What the caller can do with a request now.

This message contains a oneof named withdraw. Only a single field of the following list may be set at a time:
  - allowed
  - blocked



## Fields

| Field                                                                    | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `Allowed`                                                                | [*shared.WithdrawAllowed](../../../pkg/models/shared/withdrawallowed.md) | :heavy_minus_sign:                                                       | N/A                                                                      |
| `Blocked`                                                                | [*shared.WithdrawBlocked](../../../pkg/models/shared/withdrawblocked.md) | :heavy_minus_sign:                                                       | N/A                                                                      |
| `CanComment`                                                             | `*bool`                                                                  | :heavy_minus_sign:                                                       | True when the caller may comment.                                        |