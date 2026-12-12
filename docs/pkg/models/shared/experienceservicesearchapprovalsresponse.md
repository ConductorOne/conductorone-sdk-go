# ExperienceServiceSearchApprovalsResponse

The ExperienceServiceSearchApprovalsResponse message returns one page of approvals. Open approvals are ordered by request creation time, oldest first. History is ordered by request creation time, newest first, with one approval for each step the caller approved, denied, or reassigned. A page can hold fewer than page_size approvals while next_page_token is set.


## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `Approvals`                                                               | [][shared.ApprovalSummary](../../../pkg/models/shared/approvalsummary.md) | :heavy_minus_sign:                                                        | The approvals.                                                            |
| `NextPageToken`                                                           | `*string`                                                                 | :heavy_minus_sign:                                                        | The token for the next page. Empty when there are no more results.        |