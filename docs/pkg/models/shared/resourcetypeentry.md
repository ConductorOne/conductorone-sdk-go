# ResourceTypeEntry

ResourceTypeEntry summarizes one resource type that has action catalog entries.


## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `ActionCount`                                          | `*int64`                                               | :heavy_minus_sign:                                     | Number of action catalog entries on the resource type. |
| `ConditionCount`                                       | `*int64`                                               | :heavy_minus_sign:                                     | Number of conditions admitted for the resource type.   |
| `ResourceType`                                         | `*string`                                              | :heavy_minus_sign:                                     | Resource type, for example "task".                     |