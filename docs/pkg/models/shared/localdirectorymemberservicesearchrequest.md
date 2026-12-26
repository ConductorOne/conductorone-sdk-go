# LocalDirectoryMemberServiceSearchRequest

LocalDirectoryMemberServiceSearchRequest searches members belonging to a local directory.


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `DirectoryAppID`                                                                   | `string`                                                                           | :heavy_check_mark:                                                                 | Identifier of the local directory whose members to search.                         |
| `PageSize`                                                                         | `*int`                                                                             | :heavy_minus_sign:                                                                 | Maximum number of members to return per page (0 uses the server default; max 100). |
| `PageToken`                                                                        | `*string`                                                                          | :heavy_minus_sign:                                                                 | Pagination token returned by a previous Search response.                           |
| `Query`                                                                            | `*string`                                                                          | :heavy_minus_sign:                                                                 | Optional search query matching member display name or email.                       |
| `StatusFilter`                                                                     | [*shared.StatusFilter](../../../pkg/models/shared/statusfilter.md)                 | :heavy_minus_sign:                                                                 | Optional filter by member status in this local directory.                          |