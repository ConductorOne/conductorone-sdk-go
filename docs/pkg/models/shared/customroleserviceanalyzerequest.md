# CustomRoleServiceAnalyzeRequest

CustomRoleServiceAnalyzeRequest analyzes a saved version or an unsaved definition.

This message contains a oneof named target. Only a single field of the following list may be set at a time:
  - selector
  - definition



## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `Analyzers`                                                                                  | [][shared.Analyzers](../../../pkg/models/shared/analyzers.md)                                | :heavy_minus_sign:                                                                           | The analyzers to run. Empty runs every registered analyzer.                                  |
| `Baseline`                                                                                   | [*shared.CustomRoleVersionSelector](../../../pkg/models/shared/customroleversionselector.md) | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `Definition`                                                                                 | [*shared.CustomRoleDefinition](../../../pkg/models/shared/customroledefinition.md)           | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `Selector`                                                                                   | [*shared.CustomRoleVersionSelector](../../../pkg/models/shared/customroleversionselector.md) | :heavy_minus_sign:                                                                           | N/A                                                                                          |