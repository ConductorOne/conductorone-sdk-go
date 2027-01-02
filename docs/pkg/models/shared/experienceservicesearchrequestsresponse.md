# ExperienceServiceSearchRequestsResponse

The ExperienceServiceSearchRequestsResponse message returns one page of requests, newest first. A page may contain fewer requests than requested while next_page_token is set.


## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `NextPageToken`                                                         | `*string`                                                               | :heavy_minus_sign:                                                      | The token for the next page. Empty when there are no more results.      |
| `Requests`                                                              | [][shared.RequestSummary](../../../pkg/models/shared/requestsummary.md) | :heavy_minus_sign:                                                      | The requests.                                                           |