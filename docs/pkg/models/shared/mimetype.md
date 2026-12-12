# MimeType

The raster format of data. Currently always WebP.

## Example Usage

```go
import (
	"github.com/conductorone/conductorone-sdk-go/pkg/models/shared"
)

value := shared.MimeTypeImageMimeTypeUnspecified

// Open enum: custom values can be created with a direct type cast
custom := shared.MimeType("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `MimeTypeImageMimeTypeUnspecified` | IMAGE_MIME_TYPE_UNSPECIFIED        |
| `MimeTypeImageMimeTypePng`         | IMAGE_MIME_TYPE_PNG                |
| `MimeTypeImageMimeTypeWebp`        | IMAGE_MIME_TYPE_WEBP               |
| `MimeTypeImageMimeTypeJpeg`        | IMAGE_MIME_TYPE_JPEG               |
| `MimeTypeImageMimeTypeSvg`         | IMAGE_MIME_TYPE_SVG                |