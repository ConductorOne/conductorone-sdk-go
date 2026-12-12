# CappedCount

A count that stops at a small limit, for badges.


## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `Count`                                                             | `*int`                                                              | :heavy_minus_sign:                                                  | The number of items, at most 10.                                    |
| `HasMore`                                                           | `*bool`                                                             | :heavy_minus_sign:                                                  | True when there are more items than count. Show the count as "10+". |