# TextFieldWithPresets

TextFieldWithPresets renders a free-text input alongside a list of presets
 that you define. Picking a preset fills the input, and the user can still
 edit the text before submitting.


## Fields

| Field                                                                     | Type                                                                      | Required                                                                  | Description                                                               |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `Multiline`                                                               | `*bool`                                                                   | :heavy_minus_sign:                                                        | Render the input as a multiline textarea.                                 |
| `Presets`                                                                 | [][shared.TextFieldPreset](../../../pkg/models/shared/textfieldpreset.md) | :heavy_minus_sign:                                                        | The presets offered to the user, in display order.                        |