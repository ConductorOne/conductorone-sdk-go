# ReviewDecisionResult

The result of saving or discarding one pending review decision, read back after the write. Concurrent changes can make it stale.

This message contains a oneof named result. Only a single field of the following list may be set at a time:
  - saved
  - discarded
  - conflict
  - rejected



## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `Conflict`                                                                               | [*shared.ReviewDecisionConflict](../../../pkg/models/shared/reviewdecisionconflict.md)   | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Discarded`                                                                              | [*shared.ReviewDecisionDiscarded](../../../pkg/models/shared/reviewdecisiondiscarded.md) | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `ItemID`                                                                                 | `*string`                                                                                | :heavy_minus_sign:                                                                       | The review item ID from the input.                                                       |
| `Rejected`                                                                               | [*shared.ActionRejection](../../../pkg/models/shared/actionrejection.md)                 | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `Saved`                                                                                  | [*shared.SavedDecision](../../../pkg/models/shared/saveddecision.md)                     | :heavy_minus_sign:                                                                       | N/A                                                                                      |