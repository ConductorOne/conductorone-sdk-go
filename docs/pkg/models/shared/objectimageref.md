# ObjectImageRef

A versioned reference to an application's icon or a person's avatar, not permission to read it. References always select a canonical, non-animated raster derivative contained within 128 by 128 pixels; they never select a URL or an original upload.

This message contains a oneof named owner. Only a single field of the following list may be set at a time:
  - appIcon
  - userAvatar



## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `AppIcon`                                                                         | [*shared.AppRef](../../../pkg/models/shared/appref.md)                            | :heavy_minus_sign:                                                                | N/A                                                                               |
| `UserAvatar`                                                                      | [*shared.UserRef](../../../pkg/models/shared/userref.md)                          | :heavy_minus_sign:                                                                | N/A                                                                               |
| `Version`                                                                         | `*string`                                                                         | :heavy_minus_sign:                                                                | The current image version: 1 to 64 ASCII letters, digits, underscores or hyphens. |