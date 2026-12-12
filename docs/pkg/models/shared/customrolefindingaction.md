# CustomRoleFindingAction

FindingAction is one remedy offered by a finding.


## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `JSONPatch`                                                                                      | `*string`                                                                                        | :heavy_minus_sign:                                                                               | For FINDING_ACTION_KIND_FIX, an RFC 6902 JSON Patch against the definition.                      |
| `Kind`                                                                                           | [*shared.CustomRoleFindingActionKind](../../../pkg/models/shared/customrolefindingactionkind.md) | :heavy_minus_sign:                                                                               | The kind of remedy.                                                                              |
| `Label`                                                                                          | `*string`                                                                                        | :heavy_minus_sign:                                                                               | The label shown for the remedy.                                                                  |