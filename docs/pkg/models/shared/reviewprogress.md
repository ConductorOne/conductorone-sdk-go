# ReviewProgress

The caller's progress in an access review, as shown in ConductorOne. Decisions locked by an in-flight submission are counted in total but in neither submitted nor saved until their items complete.


## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `AsOf`                                                                               | [*time.Time](https://pkg.go.dev/time#Time)                                           | :heavy_minus_sign:                                                                   | N/A                                                                                  |
| `Saved`                                                                              | `*int`                                                                               | :heavy_minus_sign:                                                                   | The number of saved decisions that are not submitted.                                |
| `Submitted`                                                                          | `*int`                                                                               | :heavy_minus_sign:                                                                   | The number of items the caller completed.                                            |
| `Total`                                                                              | `*int`                                                                               | :heavy_minus_sign:                                                                   | The number of open items assigned to the caller plus the items the caller completed. |