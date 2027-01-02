# ExperienceServiceListRequestActivityResponse

The ExperienceServiceListRequestActivityResponse message returns one page of the request's history, newest first. Events the caller may not see are omitted.


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `Events`                                                              | [][shared.ActivityEvent](../../../pkg/models/shared/activityevent.md) | :heavy_minus_sign:                                                    | The events.                                                           |
| `NextPageToken`                                                       | `*string`                                                             | :heavy_minus_sign:                                                    | The token for the next page. Empty when there are no more results.    |