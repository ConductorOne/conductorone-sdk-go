# LocalDirectoryMemberServiceSearchResponse

LocalDirectoryMemberServiceSearchResponse returns a page of local directory members.


## Fields

| Field                                                                                       | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `List`                                                                                      | [][shared.LocalDirectoryMember](../../../pkg/models/shared/localdirectorymember.md)         | :heavy_minus_sign:                                                                          | Members matching the search request.                                                        |
| `NextPageToken`                                                                             | `*string`                                                                                   | :heavy_minus_sign:                                                                          | Pagination token to retrieve the next page of results, or empty when no more results exist. |