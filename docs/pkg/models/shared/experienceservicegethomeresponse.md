# ExperienceServiceGetHomeResponse

The ExperienceServiceGetHomeResponse message returns the caller's home summary. A section that cannot be loaded is marked unavailable; the others are still returned.


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `Approvals`                                                          | [*shared.HomeApprovals](../../../pkg/models/shared/homeapprovals.md) | :heavy_minus_sign:                                                   | N/A                                                                  |
| `Expiring`                                                           | [*shared.HomeGrants](../../../pkg/models/shared/homegrants.md)       | :heavy_minus_sign:                                                   | N/A                                                                  |
| `Requests`                                                           | [*shared.HomeRequests](../../../pkg/models/shared/homerequests.md)   | :heavy_minus_sign:                                                   | N/A                                                                  |
| `Reviews`                                                            | [*shared.HomeReviews](../../../pkg/models/shared/homereviews.md)     | :heavy_minus_sign:                                                   | N/A                                                                  |