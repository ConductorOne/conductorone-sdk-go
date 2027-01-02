# TextFieldPreset

TextFieldPreset is a single selectable preset for a TextFieldWithPresets field.


## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `DisplayName`                                                                    | `*string`                                                                        | :heavy_minus_sign:                                                               | Optional label for the preset. Clients that don't support labels show the value. |
| `Value`                                                                          | `*string`                                                                        | :heavy_minus_sign:                                                               | Text written into the field when the preset is picked.                           |