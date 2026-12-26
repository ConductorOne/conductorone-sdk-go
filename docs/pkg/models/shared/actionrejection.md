# ActionRejection

A change that was not accepted. No retry is implied by this result.


## Fields

| Field                                                            | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `FieldIds`                                                       | []`string`                                                       | :heavy_minus_sign:                                               | For invalid form values, the names of missing or invalid fields. |
| `Reason`                                                         | [*shared.Reason](../../../pkg/models/shared/reason.md)           | :heavy_minus_sign:                                               | Why the change was rejected.                                     |