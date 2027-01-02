# AppUserMergeRulesDecision

Why a rules merge plan paired two accounts and which one it keeps.


## Fields

| Field                                                                                        | Type                                                                                         | Required                                                                                     | Description                                                                                  |
| -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `RuleMatch`                                                                                  | [*shared.AppUserMergeRuleMatch](../../../pkg/models/shared/appusermergerulematch.md)         | :heavy_minus_sign:                                                                           | N/A                                                                                          |
| `RuleSetVersion`                                                                             | `*int64`                                                                                     | :heavy_minus_sign:                                                                           | The version of the application's merge rules the pair was found with.                        |
| `SurvivorChosenBy`                                                                           | [*shared.SurvivorChosenBy](../../../pkg/models/shared/survivorchosenby.md)                   | :heavy_minus_sign:                                                                           | How the kept account was chosen.                                                             |
| `SurvivorChosenByUserID`                                                                     | `*string`                                                                                    | :heavy_minus_sign:                                                                           | The ID of the user who chose the kept account. Set only when survivor_chosen_by is REVIEWER. |