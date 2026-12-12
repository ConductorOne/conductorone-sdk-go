# ServiceNowReviewSubject

Who or what has the access under review.

This message contains a oneof named subject. Only a single field of the following list may be set at a time:
  - user
  - other



## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `Other`                                                                        | [*shared.ReviewOtherSubject](../../../pkg/models/shared/reviewothersubject.md) | :heavy_minus_sign:                                                             | N/A                                                                            |
| `User`                                                                         | [*shared.Person](../../../pkg/models/shared/person.md)                         | :heavy_minus_sign:                                                             | N/A                                                                            |