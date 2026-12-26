# ApprovalContextItem

One piece of evidence shown with an approval.


## Fields

| Field                                      | Type                                       | Required                                   | Description                                |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `Label`                                    | `*string`                                  | :heavy_minus_sign:                         | The label, such as "Risk".                 |
| `ObservedAt`                               | [*time.Time](https://pkg.go.dev/time#Time) | :heavy_minus_sign:                         | N/A                                        |
| `Source`                                   | `*string`                                  | :heavy_minus_sign:                         | Where the evidence came from.              |
| `Value`                                    | `*string`                                  | :heavy_minus_sign:                         | The value.                                 |