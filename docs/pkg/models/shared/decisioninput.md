# DecisionInput

A decision to save.


## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `Choice`                                                                               | [*shared.DecisionInputChoice](../../../pkg/models/shared/decisioninputchoice.md)       | :heavy_minus_sign:                                                                     | The decision.                                                                          |
| `ItemID`                                                                               | `*string`                                                                              | :heavy_minus_sign:                                                                     | The review item ID.                                                                    |
| `Reason`                                                                               | `*string`                                                                              | :heavy_minus_sign:                                                                     | The reason. Required when the item's current step requires a reason for this decision. |