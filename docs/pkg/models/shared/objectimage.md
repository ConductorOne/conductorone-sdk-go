# ObjectImage

One permitted image and its owner reference. The reference and pixels are disclosed together, only when the caller may currently read the owner (the person or the application) in ConductorOne.


## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `Data`                                                                            | `*string`                                                                         | :heavy_minus_sign:                                                                | The canonical, non-animated raster bytes, not an original upload. At most 32 KiB. |
| `Height`                                                                          | `*int64`                                                                          | :heavy_minus_sign:                                                                | The actual encoded height in pixels, from 1 to 128.                               |
| `MimeType`                                                                        | [*shared.MimeType](../../../pkg/models/shared/mimetype.md)                        | :heavy_minus_sign:                                                                | The raster format of data. Currently always WebP.                                 |
| `Ref`                                                                             | [*shared.ObjectImageRef](../../../pkg/models/shared/objectimageref.md)            | :heavy_minus_sign:                                                                | N/A                                                                               |
| `Width`                                                                           | `*int64`                                                                          | :heavy_minus_sign:                                                                | The actual encoded width in pixels, from 1 to 128.                                |