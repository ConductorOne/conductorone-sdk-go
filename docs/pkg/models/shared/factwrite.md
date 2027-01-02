# FactWrite

FactWrite declares one fact an action changes.


## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `Fact`                                                 | `*string`                                              | :heavy_minus_sign:                                     | Fact name.                                             |
| `Op`                                                   | [*shared.Op](../../../pkg/models/shared/op.md)         | :heavy_minus_sign:                                     | How the action changes the fact.                       |
| `ResourceType`                                         | `*string`                                              | :heavy_minus_sign:                                     | Resource type the fact belongs to.                     |
| `Target`                                               | [*shared.Target](../../../pkg/models/shared/target.md) | :heavy_minus_sign:                                     | Whose fact the action changes.                         |