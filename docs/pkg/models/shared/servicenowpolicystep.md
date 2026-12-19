# ServiceNowPolicyStep

A policy step.


## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `Count`                                                    | `*int`                                                     | :heavy_minus_sign:                                         | The number of steps in the policy.                         |
| `DisplayName`                                              | `*string`                                                  | :heavy_minus_sign:                                         | The step name.                                             |
| `ID`                                                       | `*string`                                                  | :heavy_minus_sign:                                         | The step ID. Send it back with a decision or reassignment. |
| `Index`                                                    | `*int`                                                     | :heavy_minus_sign:                                         | The step's position, starting at 1.                        |