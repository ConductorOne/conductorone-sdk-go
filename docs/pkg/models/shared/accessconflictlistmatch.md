# AccessConflictListMatch

AccessConflictListMatch is why an entitlement is in one of a conflict
 monitor's lists: added to the list directly, through duties in the list, or
 both.


## Fields

| Field                                                                                     | Type                                                                                      | Required                                                                                  | Description                                                                               |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `Direct`                                                                                  | `*bool`                                                                                   | :heavy_minus_sign:                                                                        | Whether the entitlement was added to the list directly.                                   |
| `Duties`                                                                                  | [][shared.AccessConflictDutyMatch](../../../pkg/models/shared/accessconflictdutymatch.md) | :heavy_minus_sign:                                                                        | The duties in the list that the entitlement is mapped to, ordered by duty<br/> ID, then app. |