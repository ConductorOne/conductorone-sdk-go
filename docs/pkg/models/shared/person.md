# Person

A person shown in the ServiceNow experience. Fields come from the ConductorOne user records the caller can see, filtered the same way as in the ConductorOne web app.


## Fields

| Field                                                                  | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `Avatar`                                                               | [*shared.ObjectImageRef](../../../pkg/models/shared/objectimageref.md) | :heavy_minus_sign:                                                     | N/A                                                                    |
| `DisplayName`                                                          | `*string`                                                              | :heavy_minus_sign:                                                     | The person's display name.                                             |
| `Email`                                                                | `*string`                                                              | :heavy_minus_sign:                                                     | The person's email address, when the caller can see it.                |
| `ID`                                                                   | `*string`                                                              | :heavy_minus_sign:                                                     | The ConductorOne user ID.                                              |